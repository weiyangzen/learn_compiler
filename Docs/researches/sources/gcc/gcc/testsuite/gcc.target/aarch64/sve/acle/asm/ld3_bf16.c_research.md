# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/ld3_bf16.c

## Purpose
This file is an AArch64 SVE ACLE assembly-regression test for `ld3` behavior. Its job is to verify tuple load coverage for three-register SVE loads with base, indexed, and vnum addressing and to prove that GCC lowers the chosen intrinsic calls into the expected `ld3h` encodings for structured tuple loads whose element width follows the suffix type.
The source is intentionally declarative: it pairs regex comments with macro-generated wrappers so the testsuite can detect backend regressions in addressing-mode selection without relying on runtime execution.

## Important APIs/Data Structures
- Uses `TEST_LOAD` macro scaffolding to declare small wrapper functions and compare expected assembly comments against emitted code.
- The core ACLE entry points under test are `svbfloat16x3_t`, `svcnth`, `svld3`, `svld3_bf16`, `svld3_vnum`, `svld3_vnum_bf16`.
- The returned value is an SVE tuple object `svbfloat16x3_t`, which models 3 destination Z registers loaded together by `ld3h`.
- `svcnth()` is used to express VL-scaled pointer motion in C so the test can check whether GCC keeps the adjustment in addressing mode form or lowers it to helper instructions such as `incb`, `decb`, or `addvl`.

## Control Flow
- Each comment block defines an expected assembly pattern for one wrapper function, and the following macro invocation emits the corresponding C test body for that case.
- The wrappers cover direct base addressing, scalar index addressing, immediate VL multiples, negative VL multiples, and `vnum` helpers so GCC must choose between immediate `mul vl` forms and synthesized address updates when the displacement is out of range.
- There are 24 wrappers total, with 12 `vnum` cases and 1 explicit scalar-index cases; every path still reduces to a single `ld3h` tuple load before returning.

## Dependencies
- The file depends on `test_sve_acle.h` for the `TEST_*` macro definitions and the `check-function-bodies` harness contract used throughout this SVE ACLE assembly testsuite.
- It also depends on AArch64 SVE code generation being available, because the expected mnemonics are `ld3h`-family instructions over predicate register `p0` and Z registers.
- No project-local runtime helpers are called directly in the source body; all behavior is expressed through ACLE intrinsic calls embedded in macro arguments.

## Integration Points
- The main integration point is GCC testsuite assembly verification: `dg-final { check-function-bodies ... }` matches each named wrapper against the regex in the preceding comment block.
- The wrapper pairs typed intrinsics like `svld3_bf16` with overloaded spellings like `svld3`, so the same load shape is validated through both ACLE API surfaces.
- Because every wrapper name is unique and appears in the regex comments, failures localize cleanly to a single addressing form or constant-range boundary within this source file.

## Risks
- The primary risk is brittle assembly matching: harmless instruction-selection changes, register-allocation differences, or alternative but valid address materialization strategies can fail the regex even when semantics are unchanged.
- Tuple loads add pressure on register grouping syntax (`{z0...}`) and VL-displacement limits. Backend changes to when `incb`/`decb`/`addvl` are preferred can invalidate expectations around the edge constants in this file.
- The file does not execute runtime assertions, so it cannot catch semantic mismatches that still happen to print the expected mnemonic pattern.

## Test/Build Signals
- Build gating is encoded entirely in DejaGNU directives at the top of the file: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } } */`.
- A healthy compile should emit 24 named functions, from `ld3_bf16_base` through `ld3_vnum_bf16_x1`, each ending in a single `ld3h`-family load and `ret` according to the regex comments.
- Constant-boundary signals in this file include variants `0`, `1`, `2`, `3`, `21`, `24`, `m1`, `m2`, `m3`, `m24` ...; these are the first places to inspect if codegen around immediate ranges regresses.
