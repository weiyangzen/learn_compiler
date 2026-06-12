# Research: sources/gcc/gcc/m2/gm2-libs-ch/cgetopt.c

## Purpose
Wraps `getopt`, `getopt_long`, and option-array construction for Modula-2 callers.

## Important APIs/Data Structures
- Exported functions: cgetopt_getopt, cgetopt_cgetopt_long, cgetopt_cgetopt_long_only, cgetopt_InitOptions, cgetopt_KillOptions, cgetopt_SetOption, cgetopt_GetLongOptionArray, _M2_cgetopt_init
- Runtime hooks/registration points: _M2_cgetopt_init, _M2_cgetopt_finish
- Direct includes: config.h, system.h, getopt.h

## Control Flow
Each wrapper calls the libc getopt routine first, then snapshots the global getopt state into exported `cgetopt_*` variables so Modula-2 code can observe the results without depending on libc globals. A small heap-allocated `cgetopt_Options` wrapper owns the `struct option` array used for long options.

## Dependencies
Direct textual dependencies come from: config.h, system.h, getopt.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks.

## Risks
`cgetopt_SetOption` reallocates by replacing `cinfo` with a fresh `malloc` without preserving earlier entries, so callers must use it carefully or risk losing previously defined options.

## Test/Build Signals
Build signals include successful compilation of the wrapper plus correct registration or initialization through runtime hook symbols such as _M2_cgetopt_init, _M2_cgetopt_finish. There are no file-local tests; validation comes from library/runtime integration tests and from exercising the wrapped host functionality.
