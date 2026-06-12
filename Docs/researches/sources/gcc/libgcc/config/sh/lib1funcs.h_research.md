# Research: sources/gcc/libgcc/config/sh/lib1funcs.h

## Purpose
Defines the macro layer used by SuperH libgcc assembly sources to abstract ELF/non-ELF symbol rules, aliases, function annotations, endianness-sensitive register pairing, and delay-slot branch syntax.

## Important APIs/Data Structures
- Key macros/constants: LOCAL, FUNC, HIDDEN_FUNC, HIDDEN_ALIAS, ENDFUNC0, ENDFUNC, CONCAT, GLOBAL0, GLOBAL, ALIAS, FMOVD_WORKS, DR00, DR01, DR20, DR21, DR40, and 3 more.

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
