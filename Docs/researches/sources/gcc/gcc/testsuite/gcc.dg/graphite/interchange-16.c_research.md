# Research: sources/gcc/gcc/testsuite/gcc.dg/graphite/interchange-16.c

## Purpose
This Graphite regression is an executable loop-transform test for `interchange 16`. It relies on a concrete runtime result so Graphite analysis or transformation passes can run without changing program semantics.

## Important APIs/Data Structures
- Testsuite contract: No `dg-*` directives are embedded in the file body, so behavior is driven mainly by the file name, default testsuite rules, and any compiler flags passed by the surrounding harness.
- Defined functions: `spread_i1`, `main`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.

## Control Flow
1. `spread_i1` is a carrier for 1 `for` loop(s), 1 `while` loop(s).
2. `main` is a carrier for no explicit loop.
3. `main` acts as the observable endpoint: it initializes data, invokes the kernel under test, and aborts when a transform changes the expected result.

## Dependencies
- The file depends on GCC Graphite support and on the loop-optimization switches selected by the testsuite, because SCoP discovery and polyhedral transforms are the feature under test.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

## Integration Points
- The file integrates with Graphite testsuite conventions by pairing compact affine loop kernels with dump scans or runtime checks that reveal whether SCoP detection and schedule rewriting behaved as expected.
- Its effective contract is between source-level bounds/access patterns and Graphite SCoP discovery, schedule construction, dependence reasoning, and isl AST emission; small textual changes can move the loop out of the targeted polyhedral subset.
- When `main` is present, the file also integrates with the runtime harness through `abort()`-based checking so legality is validated semantically rather than only by dump text.

## Risks
- Graphite tests are sensitive to profitability heuristics, SCoP detection boundaries, and isl code-generation details, so behavior can shift even when the optimized program remains correct.
- Runtime cases rely on carefully chosen constants and array extents; target-width differences or altered trip counts could change the numeric oracle and obscure the transform being tested.

## Test/Build Signals
- No explicit `dg-do` appears in the file body, so surrounding testsuite defaults determine whether the case is compile-only or executable.
- Where `main` is present, a successful compile is only part of the signal; the executable must also preserve the expected value and avoid `abort()`.
