# Research: sources/gcc/gcc/m2/gm2-libs-ch/M2LINK.c

## Purpose
Defines bootstrap flags that force static module initialization order during minimal GNU Modula-2 bootstrap builds.

## Important APIs/Data Structures
- Direct includes: config.h, system.h, ansidecl.h, math.h, stdbool.h, gm2-libs-host.h

## Control Flow
There is no executable control flow beyond static initialization of two exported globals. The values intentionally bias the runtime toward static/bootstrap-safe initialization behavior.

## Dependencies
Direct textual dependencies come from: config.h, system.h, ansidecl.h, math.h, stdbool.h, gm2-libs-host.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks.

## Risks
The globals alter initialization policy process-wide, so using this object outside bootstrap scenarios could mask ordering bugs in the real runtime.

## Test/Build Signals
Build confidence mainly comes from successful compilation on the target host and from runtime/library integration tests that exercise the wrapped host API. The file itself does not embed self-tests.
