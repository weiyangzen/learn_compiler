# Research: sources/gcc/gcc/m2/gm2-libs-ch/dtoa.cc

## Purpose
Implements double-precision string parsing and formatting helpers used by the Modula-2 runtime libraries.

## Important APIs/Data Structures
- Exported functions: dtoa_strtod, dtoa_calcmaxsig, dtoa_calcdecimal, dtoa_calcsign, dtoa_dtoa, _M2_dtoa_init, _M2_dtoa_ctor
- Runtime hooks/registration points: _M2_dtoa_init, _M2_dtoa_finish, _M2_dtoa_dep, _M2_dtoa_ctor
- Direct includes: config.h, system.h, ansidecl.h, gm2-libs-host.h, m2rts.h

## Control Flow
`dtoa_strtod` validates that the full string parses and reports conversion errors through an out-parameter. Formatting uses `snprintf` in scientific notation, strips sign/decimal/exponent markers into a packed digit string, and reports the decimal-point position separately so higher-level Modula-2 code can choose the final textual layout.

## Dependencies
Direct textual dependencies come from: config.h, system.h, ansidecl.h, gm2-libs-host.h, m2rts.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks. The presence of `_M2_*_ctor` or module-registration hooks shows that runtime startup order matters for this component.

## Risks
Formatting allocates heap memory that callers must release, and the helper logic mutates the formatted buffer in place. Output shape also depends on C library `snprintf` formatting behavior.

## Test/Build Signals
Build signals include successful compilation of the wrapper plus correct registration or initialization through runtime hook symbols such as _M2_dtoa_init, _M2_dtoa_finish, _M2_dtoa_dep, _M2_dtoa_ctor. There are no file-local tests; validation comes from library/runtime integration tests and from exercising the wrapped host functionality.
