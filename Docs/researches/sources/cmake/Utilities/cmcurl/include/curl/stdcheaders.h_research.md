# Research: sources/cmake/Utilities/cmcurl/include/curl/stdcheaders.h

## Purpose
`stdcheaders.h` is a small compatibility shim that declares a handful of standard C/POSIX functions used by curl code paths on platforms or compilation modes where prototypes may otherwise be missing.

## Important APIs/data structures
- Includes `<sys/types.h>`.
- Declares `fread`, `fwrite`, `strcasecmp`, and `strncasecmp`.

## Control flow
There is no runtime logic. The file’s role is to make identifiers visible to the compiler before they are referenced elsewhere, especially for callback typechecking and portable builds.

## Dependencies
- Depends on `size_t` from `<sys/types.h>`.
- The `FILE` type used by `fread`/`fwrite` is not introduced here, so this header assumes a surrounding include context that already provides it or that consumers only need the declarations in limited compilation paths.

## Integration points
- `typecheck-gcc.h` compares callback signatures against `fread` and `fwrite`, so availability of those prototypes matters for compile-time callback compatibility checks.
- The case-insensitive string functions support portability for code that expects POSIX `strcasecmp` APIs.

## Risks
- This header intentionally provides bare declarations; if it is included in an environment without `FILE` being defined first, compilation may depend on include order.
- Re-declaring standard functions can create conflicts if the platform headers use incompatible prototypes.
- The narrow scope means it is easy to overlook when reasoning about where `fread`/`strcasecmp` prototypes are coming from in a nonstandard build.

## Test/build signals
- Successful compilation using this header is a portability signal rather than a functional one.
- Its existence indicates the vendored curl tree still carries fallback declarations instead of assuming uniform libc header behavior.
- The small surface makes it suitable for header-order regression tests, especially around `FILE` visibility and GCC typecheck paths.
