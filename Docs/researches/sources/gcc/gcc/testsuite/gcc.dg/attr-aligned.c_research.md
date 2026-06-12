# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-aligned.c

## Purpose
This broad compile-only regression test maps out the maximum alignment GCC should accept for types, globals, functions, and local variables, and it verifies that requests above the object-file limit are rejected. It also cross-checks the C11 `_Alignas` spelling against the GNU attribute spelling.

## Important APIs/Data Structures
- `Macros `ALIGN`, `ALIGN_MAX_HARD`, `ALIGN_MAX_STATIC`, `ALIGN_MAX_AUTO`, and `ALIGN_TOO_BIG_OFILE` encode target-aware alignment limits.`
- `Types, globals, functions, and local variables are tested with both `__attribute__((aligned))` and `_Alignas`.`
- `Functions `accept_local_attribute_aligned`, `accept_local_alignas`, and `reject_local_align` cover accepted and rejected local cases.`

## Control Flow
The file computes target-sensitive maxima with preprocessor logic, then instantiates aligned typedefs, globals, and local variables at those limits. `_Static_assert` confirms the accepted cases, while dedicated declarations at `ALIGN_TOO_BIG_OFILE` are annotated with the errors expected for rejected cases.

## Dependencies
Important harness options: `dg-options "-Wno-pedantic" `.

## Integration Points
This is a cross-cutting test for alignment parsing, target limits, object-file constraints, and the equivalence of GNU and standard alignment syntax. The opening source comment frames the testcase as: PR c/87795 - Excessive alignment permitted for functions and labels { dg-do compile } { dg-options "-Wno-pedantic" }.

## Risks
Because the valid maximum varies by target family, this file encodes substantial target knowledge. Regressions can show up either as silent over-acceptance or as overly strict rejection.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 5 expected error annotation(s).
