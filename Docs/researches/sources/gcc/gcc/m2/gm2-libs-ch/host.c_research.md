# Research: sources/gcc/gcc/m2/gm2-libs-ch/host.c

## Purpose
Provides fallback `exp10` family implementations when the host C library does not supply them.

## Important APIs/Data Structures
- Exported functions: exp10, exp10f, exp10l
- Direct includes: config.h, system.h, ansidecl.h, math.h, gm2-libs-host.h

## Control Flow
Each fallback function is compiled only when the host lacks the corresponding libc entry point. The implementation reduces `10^x` to `exp(x * ln 10)` using the widest available precision for each type.

## Dependencies
Direct textual dependencies come from: config.h, system.h, ansidecl.h, math.h, gm2-libs-host.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks. Higher-level Modula-2 modules call into these wrappers through generated foreign-function bindings or hand-written definition modules.

## Risks
The file is thin, so most risk comes from faithfully mirroring external APIs and from callers checking return values and ownership conventions correctly.

## Test/Build Signals
Build confidence mainly comes from successful compilation on the target host and from runtime/library integration tests that exercise the wrapped host API. The file itself does not embed self-tests.
