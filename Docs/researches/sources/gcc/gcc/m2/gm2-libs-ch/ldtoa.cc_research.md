# Research: sources/gcc/gcc/m2/gm2-libs-ch/ldtoa.cc

## Purpose
Implements long-double parsing and formatting helpers for the Modula-2 runtime libraries.

## Important APIs/Data Structures
- Exported functions: ldtoa_strtold, ldtoa_ldtoa, _M2_ldtoa_init, _M2_ldtoa_ctor
- Runtime hooks/registration points: _M2_ldtoa_init, _M2_ldtoa_finish, _M2_ldtoa_dep, _M2_ldtoa_ctor
- Direct includes: config.h, system.h, ansidecl.h, gm2-libs-host.h, m2rts.h

## Control Flow
`ldtoa_strtold` mirrors the double-precision parser but prefers `strtold` when available and falls back to `strtod` otherwise. Formatting reuses the helper routines from `dtoa.cc`, differing mainly in the `%LE` format string and `long double` data type.

## Dependencies
Direct textual dependencies come from: config.h, system.h, ansidecl.h, gm2-libs-host.h, m2rts.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks. The presence of `_M2_*_ctor` or module-registration hooks shows that runtime startup order matters for this component.

## Risks
The fallback to `strtod` can reduce precision on hosts without `strtold`, and the same ownership/formatting caveats as `dtoa.cc` apply.

## Test/Build Signals
Build signals include successful compilation of the wrapper plus correct registration or initialization through runtime hook symbols such as _M2_ldtoa_init, _M2_ldtoa_finish, _M2_ldtoa_dep, _M2_ldtoa_ctor. There are no file-local tests; validation comes from library/runtime integration tests and from exercising the wrapped host functionality.
