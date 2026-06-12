# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_openssl_evp_private.h

## Purpose
Provides a compatibility shim for OpenSSL EVP digest context allocation APIs so libarchive code can use `EVP_MD_CTX_new` and `EVP_MD_CTX_free` uniformly across OpenSSL releases.

## Important APIs/data structures
- Includes `<openssl/evp.h>` and `<openssl/opensslv.h>`.
- Defines inline `EVP_MD_CTX_new()` and `EVP_MD_CTX_free()` when the target OpenSSL is older than 1.1.0.
- The shim allocates `EVP_MD_CTX` with `malloc`, zeroes it with `memset`, and tears it down with `EVP_MD_CTX_cleanup` plus `free`.

## Control flow
At compile time, the header checks `OPENSSL_VERSION_NUMBER`. On modern OpenSSL, native allocation APIs should already exist and this header contributes no replacement logic. On older OpenSSL, callers include this header and transparently resolve `EVP_MD_CTX_new/free` to the inline compatibility functions.

## Dependencies
- OpenSSL EVP APIs and version macros.
- Standard `malloc`, `free`, and `memset`.

## Integration points
This header is meant for internal cryptographic consumers inside libarchive that need message-digest contexts without scattering version checks. It keeps call sites stable while the build may target multiple OpenSSL ABIs.

## Risks
The compatibility path assumes `EVP_MD_CTX` is heap-allocatable and cleanable with `EVP_MD_CTX_cleanup`, which is correct for older OpenSSL but still couples libarchive to version-specific lifecycle rules. Because the functions are defined in a header, inconsistent include ordering or conflicting upstream compatibility macros could cause duplicate-definition issues in unusual builds.

## Test/build signals
The primary signal is successful compilation against both pre-1.1 and 1.1+ OpenSSL headers. Runtime coverage should exercise digest setup and teardown under an older OpenSSL configuration to confirm no leaks or cleanup mismatches.

