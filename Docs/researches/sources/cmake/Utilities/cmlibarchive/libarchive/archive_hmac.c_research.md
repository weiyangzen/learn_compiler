# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_hmac.c

## Purpose
This file implements libarchive's internal HMAC-SHA1 abstraction on top of whichever crypto backend is available at build time.

## Important APIs/Data Structures
The file defines backend-specific static implementations of `__hmac_sha1_init`, `__hmac_sha1_update`, `__hmac_sha1_final`, and `__hmac_sha1_cleanup`, then publishes them through the constant dispatch table `__archive_hmac`. It also defines `__libarchive_hmac_build_hack()`, an always-present symbol used to avoid empty object-file problems on platforms with no supported crypto backend.

## Control Flow
Compilation selects exactly one backend branch: Apple CommonCrypto, Windows BCrypt, mbedTLS, Nettle, OpenSSL, or a stub fallback. Each branch adapts the common four-operation contract to the backend's context type and lifecycle rules. The OpenSSL branch further splits on version 3.0, using `EVP_MAC` for modern builds and `HMAC_CTX` for older ones. The Windows branch allocates reusable hash state through BCrypt and frees it in cleanup. The stub backend returns `-1` from init and no-ops elsewhere.

## Dependencies
Dependencies are entirely compile-time selected and include `<CommonCrypto/CommonHMAC.h>`, `<bcrypt.h>`, `<mbedtls/md.h>`, `<nettle/hmac.h>`, or OpenSSL headers. The file also depends on `archive_hmac_private.h` for the portable context type and dispatch-table declaration.

## Integration Points
Other libarchive code can call the macro-wrapped HMAC helpers defined in the private header without knowing which crypto backend is active. This isolates the rest of the codebase from backend-specific APIs.

## Risks
Backend behavior is not uniform: some branches set `out_len`, some rely on fixed SHA1 size, and the stub backend compiles but cannot operate. Error handling depth also varies by backend; some initialization failures are checked rigorously while update/final paths assume a valid initialized context. OpenSSL 3 and legacy OpenSSL semantics diverge enough to deserve dedicated testing.

## Test/Build Signals
The main signals are backend-matrix compilation and a common HMAC-SHA1 known-answer test run against each supported backend. Cleanup and repeated init/update/final cycles should also be verified on Windows and OpenSSL.
