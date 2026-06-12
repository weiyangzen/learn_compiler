# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/reinterpret_b.c

## Purpose
Checks that ACLE reinterpretation between count predicates and boolean predicates compiles to a register rename or no-op, without inventing arithmetic instructions.

## Important APIs/Data Structures
- Exercises `svreinterpret_b_c` and the overloaded `svreinterpret_b` entry point.
- Uses `TEST_DUAL_P_REV` and `TEST_DUAL_P` to model tied and untied predicate register assignments.

## Control Flow
- Two macro-generated functions cover a tied case (`reinterpret_b_c_tied1`) and an untied case.
- The tied case expects only `ret`; the untied case expects a single predicate `mov` before return.

## Dependencies
- Depends on `test_sve_acle.h` for `INVOKE`, `PROTO`, and predicate test macros.
- Relies on GCC dejagnu `check-function-bodies` to match the inline asm regex comments.

## Integration Points
- Verifies lowering in the AArch64 SVE ACLE front end for predicate reinterpretation overloads.
- Acts as a regression test for register allocation around `svcount_t`/`svbool_t` conversions.

## Risks
- A backend change that materializes reinterpretation with extra instructions would fail the regex.
- Macro or overload resolution regressions can silently route to the wrong intrinsic spelling.

## Test/Build Signals
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- Expected assembly signal: tied path is a no-op; untied path is a single predicate `mov`.
- Harness macros used: TEST_DUAL_P, TEST_DUAL_P_REV.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: reinterpret_b_c_tied1, reinterpret_b_c_untied.
