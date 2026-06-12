# Research: sources/gcc/libgcc/config/sh/crt.h

## Purpose
Defines SuperH CRT and assembly portability macros shared by startup and libgcc assembly sources, including symbol naming, visibility helpers, endian-sensitive FPU register aliases, and delay-slot branch helpers.

## Important APIs/Data Structures
- Key macros/constants: CONCAT, CONCAT2, GLOBAL.

## Control Flow
This file is mostly declarative: its control flow comes from the surrounding libgcc build or startup sequence that consumes these definitions.

## Dependencies
- This file has no direct C-level dependencies beyond toolchain/assembler support.

## Integration Points
- Included by target-specific libgcc or unwinder sources to parameterize shared runtime templates.

## Risks
- Macro-heavy configuration can fail indirectly: a wrong constant or alias tends to surface as miscompiled shared runtime code rather than a local build error.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Build signal: breakage usually appears in downstream soft-fp, unwinder, or CRT objects that include this header rather than in standalone compilation.
- Test signal: startup/shutdown regressions show up as process initialization failures, constructor/destructor ordering bugs, or profiling hook misbehavior.
