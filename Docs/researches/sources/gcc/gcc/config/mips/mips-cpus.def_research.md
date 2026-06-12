# Research: sources/gcc/gcc/config/mips/mips-cpus.def

## Purpose
This definition file enumerates the MIPS CPU names GCC recognizes, mapping each name to an internal processor model, ISA level, and tuning flags.

## Important APIs/Data Structures
- The file is consumed through repeated `MIPS_CPU(NAME, CPU, ISA, FLAGS)` macro expansion.
- It includes generic ISA entries (`mips1` through `mips64r6`) and many concrete processor aliases such as `orion`, `loongson2e`, `loongson3a`, `octeon*`, `sb1`, `i6400`, and more.
- Flags include tuning hints like `PTF_AVOID_BRANCHLIKELY_*` and `PTF_AVOID_IMADD`.

## Control Flow
There is no direct control flow. Consumers define `MIPS_CPU` before including the file and derive tables, option enums, or CPU info structures from the sequence of entries. Comments note that the first mention of an ISA level is its canonical name and that ordering should match GAS.

## Dependencies
- Depends on surrounding definitions for processor identifiers, ISA enums, and tuning-flag constants.
- Used by code generators such as `genopt.sh` and by backend table construction elsewhere.

## Integration Points
- Drives accepted `-march`/`-mtune` names, canonical ISA names, and processor tuning choices.
- Must stay aligned with GAS CPU-name handling and MIPS spec logic, as the comments emphasize.

## Risks
- This file is shared configuration data with downstream generators; reordering or renaming entries can change canonical option names.
- Divergence from GAS or from MIPS option-spec logic would create inconsistent user-facing CPU-name handling.

## Test/Build Signals
Signals include successful option-table generation, accepted CPU-name parsing, and code-generation/tuning tests for representative processor aliases.
