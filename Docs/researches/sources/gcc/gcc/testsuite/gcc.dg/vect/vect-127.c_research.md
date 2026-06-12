# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-127.c

## Purpose
This file is a compile-only vectorization regression test. It defines one or more loop kernels over local or global arrays and uses `dg-final` dump scans to check the vectorizer’s decision and the shape of the optimized IR.

## Important APIs/Data Structures
- Primary globals/types visible in the file: `int a0 = p[2*i + 0]`; `int a1 = p[2*i + 1]`.
- Defined entrypoints: `void foo(int *p)`.

## Control Flow
The file centers on one or more loop kernels whose bodies exercise a specific dependence, access pattern, or operation mix. Control flow is intentionally simple so the vectorizer decision is driven by the targeted loop structure rather than unrelated program logic.

Observed structural signals: 1 `for` loop(s).

## Dependencies
- No user-defined includes are present; the file depends mainly on DejaGnu directives and GCC built-ins visible in the source.

## Integration Points
- Contributes a focused regression to `gcc.dg/vect` where DejaGnu matches vectorizer dumps or successful compilation against the expected optimization outcome.

## Risks
- The loop body intentionally uses non-trivial dependence or addressing patterns, making it sensitive to alias analysis, alignment reasoning, and target-specific vector support.

## Test/Build Signals
- Expected pass/fail signals: `dg-final { scan-tree-dump "loop vectorized using 16 byte vectors" "vect" { target { vect128 && vect_hw_misalign } } }`.
