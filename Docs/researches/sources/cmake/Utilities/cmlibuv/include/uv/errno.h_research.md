# Research: sources/cmake/Utilities/cmlibuv/include/uv/errno.h

## Purpose
`uv/errno.h` normalizes libuv error codes into a stable negative-number namespace while mapping to native `errno` values where possible.

## Important APIs/Data Structures
- `UV__ERR(x)` negates system `errno` values on platforms where `EDOM > 0`.
- Reserves `UV__EOF` and `UV__UNKNOWN`, then defines libuv-private `EAI_*` values in the `-3000` range.
- Defines a large set of `UV__E*` macros, each either mapped to the platform `errno` or to a fixed fallback negative constant.

## Control Flow
- There is no runtime logic; the file is a large compile-time mapping table.
- For each error symbol, the preprocessor checks whether the platform exposes it and whether Windows remapping rules apply.
- Some branches hard-code values for platforms where standard feature macros hide certain constants, such as `EHOSTDOWN` on BSD-derived systems and `ENODATA` on FreeBSD in C builds.

## Dependencies
- Includes `<errno.h>`.
- Relies on target macros like `_WIN32`, `__APPLE__`, and the BSD-family identifiers.

## Integration Points
- `uv.h` uses these macros to define the public `uv_errno_t` enumeration and the names returned by libuv error helpers.
- Backend code can convert system failures into libuv-stable values through `uv_translate_sys_error()`.

## Risks
- The mapping table must remain synchronized with the public enum list in `uv.h`; missing entries or changed numeric assignments would break compatibility.
- Platform-specific hard-coded fallbacks are pragmatic but brittle if target C libraries change conventions.

## Test/Build Signals
- Error-name and error-message tests should validate a representative subset of mapped values on each supported platform family.
- Cross-platform ABI stability depends on these numeric assignments remaining fixed for fallback cases.
