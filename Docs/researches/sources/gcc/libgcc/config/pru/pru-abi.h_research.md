# Research: sources/gcc/libgcc/config/pru/pru-abi.h

## Purpose
This header remaps generic libgcc helper names to the PRU ELF ABI symbol names by emitting assembler aliases.

## Important APIs/Data Structures
- `RENAME_LIBRARY(GCC_NAME, AEABI_NAME)`: emits `.globl` and `.set` alias directives.
- `DECLARE_LIBRARY_RENAMES`: conditionally defined for many `L_*` build modes such as `divsi3`, `udivsi3`, `muldi3`, float conversions, and soft-fp helpers.
- `LIBGCC2_GNU_PREFIX` indicates the generic helpers use GNU-prefixed names in this configuration.

## Control Flow
- Pure preprocessor logic: exactly one relevant `L_*` macro during a libgcc build causes `DECLARE_LIBRARY_RENAMES` to expand into a symbol alias definition.

## Dependencies
- Depends on libgcc build fragments defining `L_divsi3`, `L_muldi3`, `L_fixdfdi`, etc.
- Assumes assembler supports `.set` aliases.

## Integration Points
- Included by PRU libgcc source files that need ABI-compliant symbol exports.
- Bridges generic libgcc naming and PRU ABI naming without duplicating implementations.

## Risks
- Wrong alias selection breaks ABI compatibility at link time.
- The file intentionally renames some soft-fp-excluded helpers here rather than in `sfp-machine.h`, so maintenance must keep both places aligned.

## Test/Build Signals
- Primary signal is symbol-table inspection of built libgcc objects/libraries to confirm the expected `__pruabi_*` exports resolve to the right implementations.
