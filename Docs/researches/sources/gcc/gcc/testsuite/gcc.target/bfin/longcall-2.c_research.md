# Research: sources/gcc/gcc/testsuite/gcc.target/bfin/longcall-2.c

## Purpose
This compile-only regression test creates a minimal function shape and then uses assembler scans to pin down a specific backend lowering, instruction choice, or optimization outcome.

## Important APIs/Data Structures
- Defined functions/entry points: `t1, t2, t3, t4`.
- Harness mode: `compile { target bfin-*-* }` with options `"-O2 -mlong-calls"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler=2, scan-assembler-not=4).

## Control Flow
The compiler mainly needs to lower `t1, t2, t3, t4`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bfin` target backend selected by the path.

## Integration Points
The case integrates with the Blackfin backend, especially builtin expanders, machine descriptions, and assembler pattern checks.

## Risks
Blackfin fixed-point saturation, lane ordering, and exact builtin lowering can vary across optimization levels or ABI assumptions. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile { target bfin-*-* }`. Key options are `"-O2 -mlong-calls"`. Pass/fail is partly determined by dg-final assembler scans.
