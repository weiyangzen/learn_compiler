# Research: sources/gcc/gcc/testsuite/gcc.dg/graphite/isl-ast-op-select.c

## Purpose
This Graphite regression is an executable loop-transform test for `isl ast op select`. It relies on a concrete runtime result so Graphite analysis or transformation passes can run without changing program semantics.

## Important APIs/Data Structures
- Testsuite contract: `dg-options` appears 1 time(s): dg-options "-O2 -floop-nest-optimize". `dg-require-effective-target` appears 2 time(s): dg-require-effective-target size32plus; dg-require-effective-target int32plus.
- Defined functions: `kernel_gemm`, `main`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `void *polybench_alloc_data (int, int);`.

## Control Flow
1. `kernel_gemm` is a carrier for 3 `for` loop(s).
2. `main` is a carrier for no explicit loop. It calls `polybench_alloc_data`; `kernel_gemm`.
3. `main` acts as the observable endpoint: it initializes data, invokes the kernel under test, and aborts when a transform changes the expected result.

## Dependencies
- The file depends on GCC Graphite support and on the loop-optimization switches selected by the testsuite, because SCoP discovery and polyhedral transforms are the feature under test.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.
- Target gating is explicit: dg-require-effective-target size32plus; dg-require-effective-target int32plus.

## Integration Points
- The file integrates with Graphite testsuite conventions by pairing compact affine loop kernels with dump scans or runtime checks that reveal whether SCoP detection and schedule rewriting behaved as expected.
- Its effective contract is between source-level bounds/access patterns and Graphite SCoP discovery, schedule construction, dependence reasoning, and isl AST emission; small textual changes can move the loop out of the targeted polyhedral subset.
- When `main` is present, the file also integrates with the runtime harness through `abort()`-based checking so legality is validated semantically rather than only by dump text.
- File-scope macros, globals, and fixed-size arrays are part of the integration contract because they lock in constants, strides, and alias shapes used by loop analysis.

## Risks
- Graphite tests are sensitive to profitability heuristics, SCoP detection boundaries, and isl code-generation details, so behavior can shift even when the optimized program remains correct.
- Runtime cases rely on carefully chosen constants and array extents; target-width differences or altered trip counts could change the numeric oracle and obscure the transform being tested.
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- No explicit `dg-do` appears in the file body, so surrounding testsuite defaults determine whether the case is compile-only or executable.
- Compiler flag signal: dg-options "-O2 -floop-nest-optimize".
- Where `main` is present, a successful compile is only part of the signal; the executable must also preserve the expected value and avoid `abort()`.
