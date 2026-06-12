# Research: sources/gcc/gcc/m2/gm2-libs-ch/errno.c

## Purpose
Exports the process `errno` value to Modula-2 runtime code.

## Important APIs/Data Structures
- Exported functions: errno_geterrno, _M2_errno_init
- Runtime hooks/registration points: _M2_errno_init, _M2_errno_finish
- Direct includes: config.h, system.h, ansidecl.h, gm2-libs-host.h

## Control Flow
The file has one data path: if the host exposes `errno`, return it; otherwise return `-1`. Init/finish hooks are empty.

## Dependencies
Direct textual dependencies come from: config.h, system.h, ansidecl.h, gm2-libs-host.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks. Higher-level Modula-2 modules call into these wrappers through generated foreign-function bindings or hand-written definition modules.

## Risks
The file is thin, so most risk comes from faithfully mirroring external APIs and from callers checking return values and ownership conventions correctly.

## Test/Build Signals
Build signals include successful compilation of the wrapper plus correct registration or initialization through runtime hook symbols such as _M2_errno_init, _M2_errno_finish. There are no file-local tests; validation comes from library/runtime integration tests and from exercising the wrapped host functionality.
