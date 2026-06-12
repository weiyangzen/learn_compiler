# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/leak-3.c

## Purpose
Checks leak diagnostics by constructing ownership paths where heap state is lost, propagated, or summarized across calls and regression-specific control flow.

## Important APIs and Data Structures
- Defined test entry points: `test_1`, `test_2`.
- Named data structures/types: `s1`, `s2`.
- Key runtime/library operations: `malloc`.

## Control Flow
The main flow in `test_1, test_2` uses `for` loops to drive induction-variable or buffer-bound reasoning, splits state with conditional guards before the interesting operation. Most checks are anchored immediately next to the relevant statement via `dg-warning`, `dg-message`, or analyzer builtins so GCC's testsuite can compare path facts against exact source locations.

## Dependencies
- Includes: `stdlib.h`.

## Integration Points
- Integrates with DejaGnu through `dg-skip-if`, `dg-additional-options`, `dg-bogus`, so the file is validated by expected warnings, notes, bogus-diagnostic suppression, target gating, or extra compiler flags.
- The file also integrates with GCC's analyzer state machines by using real libc-style calls or realistic reduced reproducers instead of synthetic pseudo-operations.

## Risks
- Because the test encodes a previously tricky symbolic case, small changes in path pruning, region modeling, or diagnostic deduplication can flip the expected output.

## Test/Build Signals
- Directives present: `dg-skip-if`, `dg-additional-options`, `dg-bogus`.
- Expected diagnostic themes include `leak of 'data'`.
- Target gating is part of the contract, so test pass/fail status depends on platform capabilities as well as analyzer output.
- Extra compiler options are injected directly from the source, which means reproducing failures requires honoring those file-local flags.
