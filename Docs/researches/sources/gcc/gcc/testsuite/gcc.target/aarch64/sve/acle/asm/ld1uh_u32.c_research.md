# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/ld1uh_u32.c

## Purpose
This file is an AArch64 SVE ACLE assembly-regression test for `ld1uh` behavior. Its job is to verify contiguous load coverage for base, indexed, and vector-number addressing and to prove that GCC lowers the chosen intrinsic calls into the expected `ld1h` encodings for halfword loads that are widened to the destination lane type.
The source is intentionally declarative: it pairs regex comments with macro-generated wrappers so the testsuite can detect backend regressions in addressing-mode selection without relying on runtime execution.

## Important APIs/Data Structures
- Uses `TEST_LOAD` macro scaffolding to declare small wrapper functions and compare expected assembly comments against emitted code.
- The core ACLE entry points under test are `svcntw`, `svld1uh_u32`, `svld1uh_vnum_u32`, `svuint32_t`.
- Vector/predicate-facing data types include `svuint32_t`.
- `svcntw()` is used to express VL-scaled pointer motion in C so the test can check whether GCC keeps the adjustment in addressing mode form or lowers it to helper instructions such as `incb`, `decb`, or `addvl`.

## Control Flow
- Each comment block defines an expected assembly pattern for one wrapper function, and the following macro invocation emits the corresponding C test body for that case.
- The wrappers cover base, scalar-index, immediate VL multiples, negative VL multiples, and `vnum` forms; the only branching is compile-time variation across those macros, not runtime control flow.
- There are 16 wrappers total, with 8 `vnum` forms and 1 named index forms. Immediate variants such as `0`, `1`, `7`, `8`, `m1`, `m8` ... probe instruction-selection thresholds.

## Dependencies
- The file depends on `test_sve_acle.h` for the `TEST_*` macro definitions and the `check-function-bodies` harness contract used throughout this SVE ACLE assembly testsuite.
- It also depends on AArch64 SVE code generation being available, because the expected mnemonics are `ld1h`-family instructions over predicate register `p0` and Z registers.
- No project-local runtime helpers are called directly in the source body; all behavior is expressed through ACLE intrinsic calls embedded in macro arguments.

## Integration Points
- The main integration point is GCC testsuite assembly verification: `dg-final { check-function-bodies ... }` matches each named wrapper against the regex in the preceding comment block.
- It ties the chosen ACLE entry point `svld1uh_u32` to concrete addressing expectations such as base-plus-index or `mul vl` displacement, which is how the AArch64 backend’s pattern selection is regression-tested.
- Because every wrapper name is unique and appears in the regex comments, failures localize cleanly to a single addressing form or constant-range boundary within this source file.

## Risks
- The primary risk is brittle assembly matching: harmless instruction-selection changes, register-allocation differences, or alternative but valid address materialization strategies can fail the regex even when semantics are unchanged.
- The scalar load coverage relies on exact thresholds for VL-scaled immediates and on helper instructions like `incb` or `dech` for out-of-range cases. If those thresholds move, several wrappers in this file will fail together.
- The file does not execute runtime assertions, so it cannot catch semantic mismatches that still happen to print the expected mnemonic pattern.

## Test/Build Signals
- Build gating is encoded entirely in DejaGNU directives at the top of the file: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } } */`.
- A healthy compile should emit 16 named functions, from `ld1uh_u32_base` through `ld1uh_vnum_u32_x1`, each ending in a single `ld1h`-family load and `ret` according to the regex comments.
- Constant-boundary signals in this file include variants `0`, `1`, `7`, `8`, `m1`, `m8`, `m9`; these are the first places to inspect if codegen around immediate ranges regresses.
