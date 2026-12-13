# Security

## Reporting a problem

If you find a security issue in FlyCompare, please report it privately: open the **Security** tab of this repository and choose **Report a vulnerability**. Please don't open a public issue for it.

Include what you found, how to reproduce it, and what someone could do with it. You'll get a reply as soon as possible, and the fix will credit you if you'd like.

## What's in place

- No secrets in the repository: keys live in environment variables, and `.env.example` shows names only.
- Passwords are hashed with scrypt; sign-in codes are HMAC-hashed, single-use, expire in 10 minutes and are rate-limited.
- Sessions are HttpOnly cookies stored server-side as SHA-256 hashes, with a CSRF header on every state-changing request.
- Every account endpoint is scoped to the signed-in user.
- GitHub secret scanning, push protection, CodeQL and Dependabot watch the code and its dependencies.

## Supported version

Only the live site and the latest `main` branch get security fixes.
