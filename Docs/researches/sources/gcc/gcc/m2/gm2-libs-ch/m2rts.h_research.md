# Research: sources/gcc/gcc/m2/gm2-libs-ch/m2rts.h

## Purpose
Declares lightweight macros and C prototypes for registering GNU Modula-2 runtime modules with `GM2RTS`.

## Important APIs/Data Structures
- Direct headers: GM2RTS.h

## Control Flow
The header is mostly macro glue. It normalizes C and Modula-2 registration signatures, then lets runtime modules register themselves through `M2RTS_RegisterModule_Cstr` without hand-writing the cast-heavy underlying call.

## Dependencies
Direct textual dependencies come from: GM2RTS.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks.

## Risks
The main risk is ABI drift across translation units. Changes to declarations, macros, or assumed ownership conventions can break callers without any local implementation change in this header.

## Test/Build Signals
Build confidence mainly comes from successful compilation on the target host and from runtime/library integration tests that exercise the wrapped host API. The file itself does not embed self-tests.
