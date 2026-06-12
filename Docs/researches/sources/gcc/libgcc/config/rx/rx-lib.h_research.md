# Research: sources/gcc/libgcc/config/rx/rx-lib.h

## Purpose
Sets RX floating-point build-mode aliases for the 32-bit-double configuration so shared libgcc templates can compile the correct single-precision-only variant.

## Important APIs/Data Structures
- Key macros/constants: DF, FLOAT_ONLY.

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
