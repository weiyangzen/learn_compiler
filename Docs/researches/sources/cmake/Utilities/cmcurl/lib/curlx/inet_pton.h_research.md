# Research: sources/cmake/Utilities/cmcurl/lib/curlx/inet_pton.h

## Purpose
- Declares or aliases the portable `curlx_inet_pton` helper.

## Important APIs/Data Structures
- Uses a macro alias to native `inet_pton` when available, with an Amiga-specific cast form.
- Otherwise declares `int curlx_inet_pton(int af, const char *src, void *dst);`.

## Control Flow
- Pure compile-time selection based on `HAVE_INET_PTON` and target quirks.

## Dependencies
- Includes `curl_setup.h` and standard networking headers when present.

## Integration Points
- Gives address-parsing callers a single symbol independent of whether the system or cmcurl provides the implementation.

## Risks
- Native and fallback implementations may differ in corner-case acceptance.
- Macro aliasing can obscure which implementation a given build is using.

## Test/Build Signals
- Confidence comes from build/test coverage with and without `HAVE_INET_PTON`.
- No local tests are declared in the header.

