# Research: sources/gcc/gcc/m2/gm2-libs-ch/choosetemp.c

## Purpose
Bridges the `make_temp_file` libiberty helper into the GNU Modula-2 runtime ABI.

## Important APIs/Data Structures
- Exported functions: choosetemp_make_temp_file, _M2_choosetemp_init
- Runtime hooks/registration points: _M2_choosetemp_init, _M2_choosetemp_finish
- Direct includes: config.h, system.h, libiberty.h, Gchoosetemp.h

## Control Flow
The implementation is a single forwarding wrapper from the Modula-2 ABI to libiberty `make_temp_file`, plus empty init/finish hooks to satisfy runtime linkage expectations.

## Dependencies
Direct textual dependencies come from: config.h, system.h, libiberty.h, Gchoosetemp.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks. Higher-level Modula-2 modules call into these wrappers through generated foreign-function bindings or hand-written definition modules.

## Risks
The file is thin, so most risk comes from faithfully mirroring external APIs and from callers checking return values and ownership conventions correctly.

## Test/Build Signals
Build signals include successful compilation of the wrapper plus correct registration or initialization through runtime hook symbols such as _M2_choosetemp_init, _M2_choosetemp_finish. There are no file-local tests; validation comes from library/runtime integration tests and from exercising the wrapped host functionality.
