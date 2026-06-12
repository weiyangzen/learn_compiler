# Research: sources/cmake/Utilities/cmcurl/lib/curl_memrchr.h
## Purpose
Declares or aliases reverse-memory search support in a portable way. It lets curl code call `memrchr()` semantics without worrying about system availability.

## Important APIs/Data Structures
If the platform lacks `memrchr()`, the header declares `Curl_memrchr()` and defines `memrchr(x, y, z)` as a macro alias to it. If the platform provides `memrchr()`, the header simply exposes the system declaration through `<strings.h>` when needed.

## Control Flow
The only logic is compile-time branching on `HAVE_MEMRCHR`. Runtime calls either go to libc or to curl's fallback implementation transparently.

## Dependencies
It includes `curl_setup.h` and conditionally `<strings.h>`. The API depends on standard pointer and size types.

## Integration Points
Call sites can write `memrchr(...)` and remain portable across platforms because this header normalizes the symbol. That is how modules such as `cookie.c` avoid their own feature branching.

## Risks
Macro aliasing can surprise code that expects the exact libc symbol, though within curl that is intentional. Callers must still obey normal `memrchr()` preconditions on buffer size and pointer validity.

## Test/Build Signals
`HAVE_MEMRCHR` is the important build signal. Validation should ensure both branches present consistent semantics to callers.
