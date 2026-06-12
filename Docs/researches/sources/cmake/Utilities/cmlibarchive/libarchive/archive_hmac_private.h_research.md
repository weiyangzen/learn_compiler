# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_hmac_private.h

## Purpose
This internal header defines the portable HMAC-SHA1 abstraction layer used by libarchive and selects the backend-specific context type at compile time.

## Important APIs/Data Structures
It declares `__libarchive_hmac_build_hack()`, defines `archive_hmac_sha1_ctx` differently for CommonCrypto, BCrypt, mbedTLS, Nettle, OpenSSL 3, legacy OpenSSL, or the stub case, and defines the `struct archive_hmac` dispatch table with four function pointers for init, update, final, and cleanup. The convenience macros `archive_hmac_sha1_init`, `update`, `final`, and `cleanup` indirect through the global `__archive_hmac`.

## Control Flow
The header itself has no runtime logic, but its preprocessor cascade determines the ABI and call path for all HMAC users. By routing calls through the dispatch table rather than direct function names, it lets `archive_hmac.c` hide backend-specific implementations behind one stable internal interface.

## Dependencies
Dependencies vary by branch and include Apple, Windows, mbedTLS, Nettle, or OpenSSL headers. The header is internal-only via `__LIBARCHIVE_BUILD`.

## Integration Points
This header is the contract between `archive_hmac.c` and any internal caller that needs HMAC-SHA1 services. It also preserves buildability when no crypto library is present by still exposing a valid context typedef and a guaranteed symbol.

## Risks
Compile-time feature detection determines both type layout and behavior, so configuration mistakes can produce subtle mismatches. The backend-specific context typedefs are radically different, meaning callers must treat the type opaquely and only use the provided macros.

## Test/Build Signals
Signals include successful compilation under each crypto configuration and correct linkage of the always-present build-hack symbol even when the stub backend is selected.
