# Research: sources/gcc/gcc/testsuite/gcc.dg/graphite/block-pr47654.c

## Purpose
This Graphite testsuite file exercises the `block pr47654` transformation space and validates the result through Graphite dump scans. The loop nest and optimization flags are tuned so SCoP discovery or a specific polyhedral transform leaves recognizable markers in compiler dumps.

## Important APIs/Data Structures
- Testsuite contract: `dg-final` appears 1 time(s): dg-final { scan-tree-dump "tiled by" "graphite".
- Defined functions: `foo`, `main`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.
- File-scope state and declarations: `int a[128][40];`.
- Lowering markers referenced in dump scans: `__builtin_abort`.

## Control Flow
1. `foo` is a carrier for 2 `for` loop(s).
2. `main` is a carrier for 2 `for` loop(s). It calls `foo`; `__builtin_abort`.
3. `main` acts as the observable endpoint: it initializes data, invokes the kernel under test, and aborts when a transform changes the expected result.

## Dependencies
- The file depends on GCC Graphite support and on the loop-optimization switches selected by the testsuite, because SCoP discovery and polyhedral transforms are the feature under test.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.
- Dump scans reference lowering symbols like `__builtin_abort`, tying the test to GCC's internal runtime interface and dump naming conventions.

## Integration Points
- The file integrates with Graphite testsuite conventions by pairing compact affine loop kernels with dump scans or runtime checks that reveal whether SCoP detection and schedule rewriting behaved as expected.
- Its effective contract is between source-level bounds/access patterns and Graphite SCoP discovery, schedule construction, dependence reasoning, and isl AST emission; small textual changes can move the loop out of the targeted polyhedral subset.
- When `main` is present, the file also integrates with the runtime harness through `abort()`-based checking so legality is validated semantically rather than only by dump text.
- File-scope macros, globals, and fixed-size arrays are part of the integration contract because they lock in constants, strides, and alias shapes used by loop analysis.

## Risks
- Graphite tests are sensitive to profitability heuristics, SCoP detection boundaries, and isl code-generation details, so behavior can shift even when the optimized program remains correct.
- Dump-driven checks are exposed to formatting churn in `graphite` dumps and may need updates when pass pretty-printing or internal schedule names change.
- Runtime cases rely on carefully chosen constants and array extents; target-width differences or altered trip counts could change the numeric oracle and obscure the transform being tested.
- Because many files use globals or fixed arrays, accidental type or storage-class changes can alter aliasing, lifetime, and dependence assumptions used by the compiler analysis.

## Test/Build Signals
- No explicit `dg-do` appears in the file body, so surrounding testsuite defaults determine whether the case is compile-only or executable.
- Post-compilation validation uses 1 `dg-final` check(s), usually `scan-tree-dump` assertions over optimized, OpenMP, or `graphite` dump streams.
- Referenced lowering symbols include `__builtin_abort`, confirming that the test watches a specific compiler-to-runtime interface rather than only final codegen output.
- Where `main` is present, a successful compile is only part of the signal; the executable must also preserve the expected value and avoid `abort()`.
