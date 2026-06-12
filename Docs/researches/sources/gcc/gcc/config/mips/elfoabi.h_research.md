# Research: sources/gcc/gcc/config/mips/elfoabi.h

## Purpose
This header adjusts `mips*-elf` behavior for targets that infer o32 versus o64 ABI selection from the architecture level.

## Important APIs/Data Structures
- Redefines `DRIVER_SELF_SPECS`.
- Forces presence of an ISA-level option through `MIPS_DEFAULT_ISA_LEVEL_SPEC` and `MIPS_ISA_LEVEL_SPEC`.
- Infers `-mabi=32` or `-mabi=o64` if no ABI is given, based on `MIPS_32BIT_OPTION_SPEC`.
- Removes redundant `-mfp64` under `-mabi=o64`.
- Appends `BASE_DRIVER_SELF_SPECS`.

## Control Flow
The driver rewrites options in sequence: ensure a default ISA, ensure some `-mips` option exists, infer an ABI when absent, delete a now-redundant `-mfp64`, then apply configuration-independent MIPS driver rules.

## Dependencies
- Depends on macros defined elsewhere in the MIPS target stack, particularly ISA- and ABI-selection spec fragments.

## Integration Points
- Integrates directly with driver option normalization and multilib selection.

## Risks
- Driver specs are order-sensitive; changing this sequence can alter ABI inference or multilib choice in subtle ways.
- The header assumes later compiler phases will reject impossible combinations, so some invalid cases are intentionally deferred.

## Test/Build Signals
Useful signals are driver-spec tests for ABI inference across ISA levels and multilib-selection checks for o32/o64 defaults.
