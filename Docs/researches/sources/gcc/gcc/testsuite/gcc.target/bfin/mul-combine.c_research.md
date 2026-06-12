# Research: sources/gcc/gcc/testsuite/gcc.target/bfin/mul-combine.c

## Purpose
This target-specific regression test exists to make sure combine eliminates all unnecessary instructions for the sixteen cases of hi/lo multiplications. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_bfin_compose_2x16, __builtin_bfin_extract_hi, __builtin_bfin_extract_lo, __builtin_bfin_multr_fr2x16`.
- Typedefs or packed scalar/vector aliases: `fract2x16, fract16`.
- Local macros used to shape the test: `GETVECT, DOTEST, FUNC`.
- Harness mode: `compile` with options `"-O2"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-not=2).

## Control Flow
Control flow is intentionally minimal. The file exists primarily as compiler input, with the real pass/fail signal coming from whether the backend accepts it and whether the surrounding DejaGnu directives match the generated result.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bfin` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_bfin_compose_2x16, __builtin_bfin_extract_hi, __builtin_bfin_extract_lo, __builtin_bfin_multr_fr2x16.

## Integration Points
The case integrates with the Blackfin backend, especially builtin expanders, machine descriptions, and assembler pattern checks.

## Risks
Blackfin fixed-point saturation, lane ordering, and exact builtin lowering can vary across optimization levels or ABI assumptions. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes. Runtime checks are narrow and constant-driven, so they may miss nearby corner cases even when this specific path stays green.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O2"`. Pass/fail is partly determined by dg-final assembler scans. At runtime, explicit `abort()` calls mark semantic regressions. Successful execution often returns through `exit(0)` or a plain zero result.
