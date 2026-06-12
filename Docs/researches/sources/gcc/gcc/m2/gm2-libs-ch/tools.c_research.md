# Research: sources/gcc/gcc/m2/gm2-libs-ch/tools.c

## Purpose
Provides a minimal `fancy_abort` implementation for stage2 tool builds that are not linked against full GCC support code.

## Important APIs/Data Structures
- Exported functions: fancy_abort
- Direct includes: config.h, system.h, ansidecl.h

## Control Flow
There is one failure path: any call to `fancy_abort` prints a fixed diagnostic and exits. That is enough for stage2 tools that only need a symbol definition, not GCC’s richer abort machinery.

## Dependencies
Direct textual dependencies come from: config.h, system.h, ansidecl.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks.

## Risks
The file is thin, so most risk comes from faithfully mirroring external APIs and from callers checking return values and ownership conventions correctly.

## Test/Build Signals
Build confidence mainly comes from successful compilation on the target host and from runtime/library integration tests that exercise the wrapped host API. The file itself does not embed self-tests.
