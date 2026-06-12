# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-50.c

## Purpose
This PR `tree-optimization/113421` regression verifies that multiplying an unsigned `_BitInt(1024)` initialized from `-5wb` by `-6wb` wraps to `30wb`. It protects unsigned wide-multiply semantics and constant handling for negative literals assigned to unsigned `_BitInt`.

## Important APIs/Data Structures
The test uses a single global `unsigned _BitInt(1024) a` and a `foo` helper that performs `a *= x`. An `#else` fallback defines `int a = 30` and a no-op `foo` so the file still runs on narrower targets.

## Control Flow
`main` always calls `foo(-6wb)`. On wide targets that means an actual unsigned `_BitInt` multiply; on narrower targets it is a no-op. The test aborts unless `a` compares equal to `30wb`.

## Dependencies
The file depends on C23 `_BitInt` literal parsing and unsigned wraparound semantics. DejaGnu runs it under `-std=c23 -pedantic-errors` with the usual expensive-test skips.

## Integration Points
This is a narrow regression for wide constant materialization and arithmetic lowering. It checks that optimization does not mis-handle negative `_BitInt` literals feeding an unsigned multiply.

## Risks
Wrong sign treatment during initialization or multiplication would turn the wrapped result into something other than `30`. Because the fallback path also expects `30`, the observable contract stays the same across targets.

## Test/Build Signals
Success signal: runtime completes with `a == 30wb`. Build signal: both the wide and fallback branches are self-contained and require no headers.
