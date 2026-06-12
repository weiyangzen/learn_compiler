# Research: sources/gcc/gcc/testsuite/gcc.dg/params/blocksort-part.c

## Purpose
Embeds a large excerpt of bzip2 block sorting code to stress GCC parameter handling and command-line bounds with realistic loops, macros, and stack usage.

## Important APIs/Data Structures
- Key callable symbols: `fallbackSimpleSort`, `fallbackQSort3`, `fpush`, `fswap`, `fallbackSort`, `SET_BH`, `CLEAR_BH`, `mainGtU`, `mainSimpleSort`, `mmed3`.
- Relevant macros/directives: `True`, `False`, `BZ_M_IDLE`, `BZ_M_RUNNING`, `BZ_M_FLUSHING`, `BZ_M_FINISHING`, `BZ_S_OUTPUT`, `BZ_S_INPUT`, `BZ_N_RADIX`, `BZ_N_QSORT`.

## Control Flow
This is a `compile`-time parser or declaration-semantics regression. The body exists only to present the front end with malformed syntax, nonstandard prototypes, or declaration edge cases, and the inline directives define the expected recovery behavior.

## Dependencies
- Target gating/skip logic is part of the contract, so the report depends on feature predicates as much as on the source body itself.

## Integration Points
- Integration point: parser recovery, old-style declaration handling, or prototype/type-mismatch diagnostics in the C front end.

## Risks
- Coverage is target-dependent, so a change in effective-target logic can hide or surface failures without any source change.

## Test/Build Signals
- Harness mode: `compile`.
