## 1.5.0

Use micronaut-security-utils 4.1.0: a request whose token arrives while a cold instance is still loading the published
key set waits for it instead of being rejected with 401. Start from a JDK AOT cache trained at deploy time and compile
with C1 only, so a cold instance is ready in about half the time without a burst of compilation memory.

## 1.4.0

Serve a full dashboard load from one instance: each instance accepts up to 80 concurrent requests and App Engine starts
another only past 64, above the roughly 60 calls one dashboard view makes. Before, a view spread across four new
instances, each a cold start billed for at least 15 minutes, and most calls waited over 9 seconds.
secure-http-utils 3.4.0 shares one app token per instance, so a full view fetches one token instead of one per
concurrent call.

## 1.3.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-security-utils 4.0.1 and micronaut-ui-auth 2.0.1. Upgraded gson 2.15.0.
reactor-core now follows the platform's version. Frontend: axios 1.23.0, eslint-plugin-vue 10.14.0 and vite 8.4.5.

## 1.2.0

Trust only auth's published key set for access and session tokens (micronaut-security-utils 4.0.0 and micronaut-ui-auth
2.0.0): tokens signed with the former shared HS512 key are refused, and the key set loads at startup and refreshes in
the background, so requests never fetch keys themselves.

## 1.1.0

Verify access and session tokens with the shared `TokenVerifier` (micronaut-security-utils 3.4.1 and micronaut-ui-auth
1.3.0): RS256 tokens signed by a key in auth's published key set are accepted alongside legacy HS512 tokens, which
still need `signingKey`.

## 1.0.0

Serve the shared auth routes so the header bar can sign people in and out here.
The listings themselves stay open to anyone, as they always were.

## 0.9.1

Point to the new list endpoints.

## 0.9.0

Update to versioning plugin

## 0.8.0

Fix whitescreen on deploy issue, upgrade to micronaut 5.0.5

## 0.7.0

Update micronaut to 5.0.2, update dependencies.

## 0.6.0
- Upgraded Micronaut from 4.5.4 to 5.0.0
- Upgraded Java runtime from 21 to 25
- Upgraded Gradle Shadow plugin from 8.3.8 to 9.4.1
- Upgraded App Engine Gradle plugin from 2.8.3 to 2.8.7
- Upgraded reactor-core from 3.7.8 to 3.8.5
- Upgraded gson from 2.11.0 to 2.14.0
- Upgraded micronaut-security-utils from 2.2.0 to 2.3.3
- Added build workflow for pull requests
