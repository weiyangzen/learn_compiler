# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_openssl_hmac_private.h

## Purpose
Supplies a compatibility wrapper for HMAC context allocation so libarchive can use `HMAC_CTX_new` and `HMAC_CTX_free` regardless of OpenSSL version.

## Important APIs/data structures
- Includes `<openssl/hmac.h>` and `<openssl/opensslv.h>`.
- Defines inline `HMAC_CTX_new()` and `HMAC_CTX_free()` for older OpenSSL releases.
- The fallback allocates `HMAC_CTX`, zero-initializes it, calls `HMAC_CTX_init`, and later cleans up with `HMAC_CTX_cleanup` plus `free`.

## Control flow
The header switches on the OpenSSL version macro at compile time. Newer OpenSSL builds use the library's native APIs; older builds substitute the inline allocator/free functions exposed by this header.

## Dependencies
- OpenSSL HMAC headers and version macros.
- Standard memory routines from the C library.

## Integration points
Internal HMAC-using libarchive code can include this header and write one code path for context lifecycle management. It complements the EVP compatibility header for other OpenSSL object types.

## Risks
The shim is correct only for the expected older OpenSSL object model. If downstream code mixes native and shim lifecycle rules or builds against vendor-modified OpenSSL headers, cleanup mismatches are possible. Header-level function definitions also rely on consistent translation-unit configuration.

## Test/build signals
Compilation against multiple OpenSSL versions is the main build signal. Runtime tests should create, initialize, use, and destroy HMAC contexts in a legacy-OpenSSL environment to confirm the fallback path behaves identically enough for libarchive's callers.

