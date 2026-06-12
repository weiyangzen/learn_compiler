# Research: sources/cmake/Utilities/cmcurl/lib/macos.c

## Purpose
`macos.c` contains a very small macOS-specific initialization shim. Its only job is to call `SCDynamicStoreCopyProxies()` early enough to trigger Apple's IPv4-to-IPv6 literal conversion behavior that curl wants for certain builds.

## Important APIs and Data Structures
- `Curl_macos_init()` is the only exported function.
- No custom structs are defined in this file.

## Control Flow
- The file is compiled only when `CURL_MACOS_CALL_COPYPROXIES` is defined.
- `Curl_macos_init()` calls `SCDynamicStoreCopyProxies(NULL)`, releases the returned `CFDictionaryRef` if present, and always returns `CURLE_OK`.

## Dependencies
- It depends on `macos.h` and the system header `<SystemConfiguration/SCDynamicStoreCopySpecific.h>`.
- Memory management of the returned Core Foundation object relies on `CFRelease()`.

## Integration Points
- The value returned by `SCDynamicStoreCopyProxies()` is intentionally ignored; the side effect of invoking the API is the point.
- Other curl startup code can call `Curl_macos_init()` without needing to know whether the macOS workaround is compiled in.

## Risks
- The behavior is side-effect driven and tied to Apple platform internals, so it is inherently fragile if the OS changes that proxy-call prerequisite.
- The file does not provide fallback diagnostics because the workaround is best-effort and returns success even if the call returns `NULL`.

## Test/Build Signals
- All behavior is gated by `CURL_MACOS_CALL_COPYPROXIES`.
- The narrow implementation and unconditional `CURLE_OK` return make this primarily a build/platform integration point rather than a logic-heavy unit-test target.
