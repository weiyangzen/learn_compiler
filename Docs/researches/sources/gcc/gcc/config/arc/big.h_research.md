# Research: sources/gcc/gcc/config/arc/big.h

## Purpose
`big.h` is a tiny ARC subtarget override that flips the driver default to big-endian when the user has not already asked for little-endian behavior.

## Important APIs/data structures
- It undefines and redefines `DRIVER_ENDIAN_SELF_SPECS`.
- The replacement spec string is `%{!EL:%{!mlittle-endian:-mbig-endian}}`, which injects `-mbig-endian` unless an explicit little-endian option is present.

## Control flow
- GCC driver spec processing expands `DRIVER_ENDIAN_SELF_SPECS` before the ARC backend proper sees normalized options.
- If the user does not pass `-EL` or `-mlittle-endian`, the spec rewrites the command line to include `-mbig-endian`.

## Dependencies
- Depends on `arc.h` honoring `DRIVER_ENDIAN_SELF_SPECS` inside `DRIVER_SELF_SPECS`.
- Relies on GCC's driver-spec engine and ARC option parsing for the actual endianness implementation.

## Integration points
- Acts as a subtarget include layered on top of the generic ARC target header.
- Influences byte and word endianness indirectly because `arc.h` derives `BYTES_BIG_ENDIAN` and `WORDS_BIG_ENDIAN` from `TARGET_BIG_ENDIAN`.

## Risks
- The file is simple, but it changes the ABI-visible default endianness for all code built under this subtarget.
- Any inconsistency between driver defaults and assembler/linker defaults would be difficult to diagnose because the behavior is introduced during spec rewriting rather than in ordinary C code.

## Test/build signals
- Validation comes from command-line option tests that inspect the effective `cc1` or assembler arguments and from successful big-endian ARC multilib builds.
- There is no standalone runtime logic; failures would surface as wrong-default code generation or linking against the wrong multilib variant.
