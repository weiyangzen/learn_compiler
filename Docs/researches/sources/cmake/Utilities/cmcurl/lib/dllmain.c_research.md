# Research: sources/cmake/Utilities/cmcurl/lib/dllmain.c

## Purpose
Provides a narrowly scoped Windows DLL entry point used to avoid OpenSSL thread-local memory leaks on thread detach when curl is built as a Windows DLL against a qualifying OpenSSL flavor.

## Important APIs/data structures
- `BOOL WINAPI DllMain(HINSTANCE hinstDLL, DWORD fdwReason, LPVOID lpvReserved)`
- `OPENSSL_thread_stop()`

## Control flow
- The entire file is gated to Windows DLL builds (`_WIN32 && !CURL_STATICLIB`).
- A further `PREVENT_OPENSSL_MEMLEAK` gate excludes BoringSSL, AWS-LC, and LibreSSL.
- `DllMain` ignores all events except `DLL_THREAD_DETACH`, where it calls `OPENSSL_thread_stop()`.

## Dependencies
- `curl_setup.h` for build macros.
- `<openssl/crypto.h>` when `USE_OPENSSL` is enabled.

## Integration points
- Relies on the Windows loader calling `DllMain`.
- Complements, rather than replaces, broader SSL initialization/cleanup in [`easy.c`](sources/cmake/Utilities/cmcurl/lib/easy.c).

## Risks
- `DllMain` is a constrained execution context; adding extra work here would be dangerous.
- The fix only applies for a specific SSL/backend/build matrix.

## Test/build signals
- Strongly build-config dependent.
- The surrounding comment references a specific leak issue, so regression validation is likely manual/integration-oriented rather than unit-test-based.
