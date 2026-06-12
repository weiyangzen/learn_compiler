# Research: sources/gcc/gcc/m2/gm2-libs-ch/Selective.c

## Purpose
Wraps `select(2)`, `fd_set`, and `timeval` operations behind a Modula-2 friendly C ABI.

## Important APIs/Data Structures
- Exported functions: Selective_Select, Selective_GetTime, Selective_SetTime, Selective_FdZero, Selective_FdSet, Selective_FdClr, Selective_FdIsSet, Selective_GetTimeOfDay, Selective_MaxFdsPlusOne, Selective_WriteCharRaw
- Runtime hooks/registration points: _M2_Selective_init, _M2_Selective_finish
- Direct includes: config.h, system.h, ansidecl.h, gm2-libs-host.h

## Control Flow
`Selective_Select` either forwards directly to `select(2)` or returns a dummy result when `HAVE_SELECT` is absent. The rest of the file allocates/frees `timeval` and `fd_set` objects, mutates those structures in place, and exposes single-call wrappers for `gettimeofday`, raw byte reads, raw byte writes, and simple max-fd calculation.

## Dependencies
Direct textual dependencies come from: config.h, system.h, ansidecl.h, gm2-libs-host.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks. Higher-level Modula-2 modules call into these wrappers through generated foreign-function bindings or hand-written definition modules.

## Risks
Allocation ownership is entirely manual, and the no-`HAVE_SELECT` fallback returns inert values that can hide missing platform support until runtime behavior is inspected.

## Test/Build Signals
Build signals include successful compilation of the wrapper plus correct registration or initialization through runtime hook symbols such as _M2_Selective_init, _M2_Selective_finish. There are no file-local tests; validation comes from library/runtime integration tests and from exercising the wrapped host functionality.
