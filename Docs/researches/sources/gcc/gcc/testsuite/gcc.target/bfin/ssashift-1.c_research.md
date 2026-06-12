# Research: sources/gcc/gcc/testsuite/gcc.target/bfin/ssashift-1.c

## Purpose
This target-specific compile test drives __builtin_bfin_shl_fr1x32, __builtin_bfin_shl_fr1x16 through the frontend and backend so emitted code, lowering choices, or operand constraints stay stable.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_bfin_shl_fr1x32, __builtin_bfin_shl_fr1x16`.
- Defined functions/entry points: `test_ok_pos, test_ok_neg, test_sat_max, test_sat_min, stest_ok_pos, stest_ok_neg, stest_sat_max, stest_sat_min`.
- Harness mode: `compile` with options `"-O2"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-not=2).

## Control Flow
The compiler mainly needs to lower `test_ok_pos, test_ok_neg, test_sat_max, test_sat_min, stest_ok_pos, stest_ok_neg, and 2 more`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bfin` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_bfin_shl_fr1x32, __builtin_bfin_shl_fr1x16.

## Integration Points
The case integrates with the Blackfin backend, especially builtin expanders, machine descriptions, and assembler pattern checks.

## Risks
Blackfin fixed-point saturation, lane ordering, and exact builtin lowering can vary across optimization levels or ABI assumptions. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O2"`. Pass/fail is partly determined by dg-final assembler scans.
