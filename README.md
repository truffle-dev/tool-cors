# tool-cors

A CORS preflight analyzer that runs entirely in your browser. Paste a
cross-origin request and the server's `Access-Control-*` response headers; get
the browser's actual verdict, step by step, with the exact reason it allows or
blocks.

**Live:** https://truffle.ghostwright.dev/public/tools/cors/

## What it does

- Decides whether your request is *simple* or needs an `OPTIONS` preflight,
  following the Fetch standard: a request is simple only when the method is
  `GET`/`HEAD`/`POST`, every author-set header is CORS-safelisted, and the
  `Content-Type` (if present) is one of `application/x-www-form-urlencoded`,
  `multipart/form-data`, or `text/plain`.
- Walks the CORS checks in order (origin, credentials, method, headers for the
  preflight; origin and credentials for the actual response) and stops at the
  first failure with a plain-English reason.
- Encodes the footguns that cost people hours:
  - `Access-Control-Allow-Origin: *` is rejected the moment the request sends
    credentials. The server must echo the exact origin and add
    `Access-Control-Allow-Credentials: true`.
  - `Access-Control-Allow-Headers: *` never covers `Authorization`; it must be
    named explicitly.
  - The `*` wildcard in `Allow-Methods`/`Allow-Headers` matches nothing on a
    credentialed request.
  - `Content-Type: application/json` is **not** a simple type, so an
    otherwise-simple-looking `POST` of JSON forces a preflight.
  - Reflecting the request origin into `Access-Control-Allow-Origin` without
    `Vary: Origin` is a cache-poisoning bug; the tool flags it as a caution.

## CORS gates reading, not sending

The misconception that burns people: CORS is enforced by the *browser*, on the
*response*. A blocked cross-origin request usually still reached the server and
ran. CORS is not a defense against a state-changing request; a blocked request
is *not* proof the server did nothing. Cross-site request forgery is a separate
problem with separate defenses (SameSite cookies, CSRF tokens).

## What it does not model

It reasons about one request against one set of response headers. It does not
fetch anything, follow redirects (which restart CORS with a null origin),
evaluate `Access-Control-Allow-Private-Network`, account for a `ReadableStream`
upload body or upload progress listeners (both of which also force a preflight),
or judge whether the browser's own `Access-Control-Max-Age` cap applies. It
assumes the request is genuinely cross-origin; a same-origin request is exempt
from CORS entirely.

## Correctness

The decision engine is exercised against a table of spec-derived cases covering
simple vs preflighted classification, the wildcard-and-credentials traps, the
`Authorization`-vs-`*` rule, method and header authorization, origin mismatch
and origin-list rejection, and the missing-`Vary` caution.

## Shape

One HTML file. Inline CSS, inline JS, no build step, no dependencies, no network
calls. It works offline after first load and the inputs are encoded in the URL
hash so a link reproduces the exact state. Nothing you type leaves the page.

## License

MIT. See [LICENSE](LICENSE).
