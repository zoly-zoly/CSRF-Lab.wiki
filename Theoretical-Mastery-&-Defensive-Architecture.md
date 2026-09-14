# CSRF Deep-Dive: Theoretical Mastery & Defensive Architecture

Welcome to the official Wiki for the **CSRF Masterclass Lab Suite**. This wiki is designed to be a comprehensive reference guide, shifting the focus from "how to solve the challenges" to **why the underlying mechanics fail**, how browser cookie policies operate under the hood, and how to architect bulletproof enterprise-grade defenses.

---

## 🔬 Part 1: The Browser Cookie Engine (Under the Hood)

To master or defend against CSRF, you must understand exactly how the browser handles session cookies.

### 1. The Implicit Trust Model
By default, standard browser cookie mechanics are stateless relative to the *origin* of a request.
*   If a victim has an active cookie for `bank.com`, and any page (even `evil.com`) initiates an HTTP request to `bank.com`, the browser automatically appends the `Cookie` header containing the valid session identifier.
*   The browser does not natively check *which* tab or *which* script initiated the request—it only checks if the destination domain matches the cookie's path and domain parameters. This is the **Implicit Trust Model** of HTTP.

### 2. Cookie Attributes: The Shields

| Attribute | Value | Security Impact on CSRF |
| :--- | :--- | :--- |
| **HttpOnly** | `true`/`false` | Blocks JavaScript access (`document.cookie`). Protects against XSS token theft, but **does not protect against CSRF**. |
| **Secure** | `true`/`false` | Forces the browser to send cookies only over encrypted HTTPS channels. |
| **SameSite** | `Strict` | The cookie is *never* sent on cross-site requests (even on standard link clicks). Completely blocks CSRF, but degrades user experience. |
| **SameSite** | `Lax` | The cookie is blocked on cross-site subrequests (images, forms, AJAX), but **is sent** on top-level GET navigations (like standard `<a href>` links). |
| **SameSite** | `None` | Cookies are sent on all cross-site requests (requires the `Secure` flag). Fully vulnerable to CSRF. |

---

## 🎯 Part 2: Advanced CSRF Attack Patterns & Parser Quirks

Modern security controls have forced CSRF attacks to become highly sophisticated.

### 1. Bypassing SameSite=Lax via Loose Method Handling
Most modern browsers default to `SameSite=Lax` for cookies. This means a standard cross-site `POST` request (the default for state-changing forms) will be stripped of the session cookie, blocking the CSRF.
*   **The Flaw:** Many web frameworks or backend languages treat parameters loosely (e.g. using `$_REQUEST` in PHP, or allowing routing fallbacks where an endpoint accepts both GET and POST requests).
*   **The Exploit:** If a state-changing endpoint (like `transfer.php`) accepts parameters via GET, an attacker can simply route the exploit using a GET request (such as a top-level link navigation or window redirection). Because it is a top-level GET, the browser's `SameSite=Lax` cookie **is transmitted**, bypassing the defense.

### 2. The Fallacy of Stateless Double Submit Cookies
The **Double Submit Cookie** pattern is popular because it is stateless: the server compares the form parameter `csrf_token` with the cookie `csrf_cookie` without storing anything in the session.
*   **The Flaw:** If an attacker can write a cookie to the victim's browser, they can satisfy the comparison. This can happen if the attacker controls a subdomain (e.g., `attacker.target.com` can set cookies for `.target.com`) or exploits a CRLF/header injection.
*   **The Attack:** The attacker sets the victim's cookie to `hacked_token` and submits a form containing `csrf_token=hacked_token`. Since they match, the backend validates the request, even though the token is completely arbitrary.

### 3. JSON & Content-Type Spoofing
Web APIs often process requests in JSON format. Because standard HTML forms do not support `application/json` encodings (they only support urlencoded, multipart, or plain text), developers assume JSON endpoints are inherently safe from CSRF.
*   **The Flaw:** Many JSON parsers on the backend do not strictly validate that the incoming `Content-Type` HTTP header is `application/json`.
*   **The Exploit:** If the parser blindly decodes any incoming request body as JSON, an attacker can use a standard form with `enctype="text/plain"` and craft a parameter name that represents a valid JSON payload. The browser submits it as plain text without a CORS preflight check, and the backend processes it.

---

## 🛡️ Part 3: Defensive Architecture (The Bulletproof Solution)

To secure enterprise systems against CSRF, implement a multi-layered defensive strategy:

```
                  ┌────────────────────────────────────────┐
                  │          State-Changing Request        │
                  └───────────────────┬────────────────────┘
                                      │
                                      ▼
                        [ SameSite=Lax Cookie Check ]
                                      │
                                      ├─► (Blocked if Cross-Site POST)
                                      ▼
                       [ Strict Request Method Check ]
                                      │
                                      ├─► (Reject GET requests for state changes)
                                      ▼
                        [ Synchronizer Token Pattern ]
                                      │
                                      ├─► (Cryptographically tied to active session)
                                      ▼
                         [ Execute State Change ]
```

### 1. Implement Strict Synchronizer Tokens (STP)
*   **Generate:** Generate a cryptographically secure, random token (using a CSPRNG like `random_bytes()`) per user session.
*   **Bind:** Bind the token strictly to the user's active session.
*   **Validate:** For every state-changing request (POST, PUT, DELETE), compare the submitted parameter against the session token.
*   **Reject Omissions:** If the token parameter is missing entirely, reject the request instantly.

### 2. Configure Proper SameSite Attributes
*   Configure all session cookies with `SameSite=Lax` or `SameSite=Strict`.
*   Ensure that **no GET endpoint performs state-changing operations**. Keep GET requests completely idempotent (read-only).

### 3. Bind Double Submit Cookies to Sessions
If you must use Double Submit Cookies (for example, in a stateless microservice architecture), secure them by **cryptographically signing the cookie** or binding a user identifier (like their username or session ID) into the token value, preventing attackers from forcing arbitrary matching pairs.

---
*Documentation curated by **Zoly** for the advancement of secure application architecture.*