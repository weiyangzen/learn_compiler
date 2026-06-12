# Research: sources/gcc/gcc/m2/gm2-libs-ch/UnixArgs.cc

## Purpose
Captures `argc`, `argv`, and `envp` so Modula-2 runtime code can query process arguments and environment state.

## Important APIs/Data Structures
- Exported functions: UnixArgs_GetArgC, UnixArgs_GetArgV, UnixArgs_GetEnvV, _M2_UnixArgs_init, _M2_UnixArgs_finish
- Runtime hooks/registration points: _M2_UnixArgs_init, _M2_UnixArgs_finish, _M2_UnixArgs_dep, _M2_UnixArgs_ctor
- Direct includes: config.h, m2rts.h, gm2-libs-host.h, GUnixArgs.h

## Control Flow
Module initialization records the incoming process argument/environment pointers into static globals. Later accessor functions simply return those saved values, and a constructor registers the module with `M2RTS` so the capture happens during runtime startup.

## Dependencies
Direct textual dependencies come from: config.h, m2rts.h, gm2-libs-host.h, GUnixArgs.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks. The presence of `_M2_*_ctor` or module-registration hooks shows that runtime startup order matters for this component.

## Risks
The module assumes process-global argument pointers remain valid for the runtime lifetime and offers no synchronization around those globals.

## Test/Build Signals
Build signals include successful compilation of the wrapper plus correct registration or initialization through runtime hook symbols such as _M2_UnixArgs_init, _M2_UnixArgs_finish, _M2_UnixArgs_dep, _M2_UnixArgs_ctor. There are no file-local tests; validation comes from library/runtime integration tests and from exercising the wrapped host functionality.
