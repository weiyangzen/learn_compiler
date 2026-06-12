# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/malloc-CWE-590-examples.c

## Purpose
Exercises heap allocation state tracking, including nullability, ownership transfer, path splitting, interprocedural summaries, and diagnostic formatting for malloc-family calls.

## Important APIs and Data Structures
- Defined test entry points: `foo_1`, `foo_2`.
- Macro surface: `MAX_SIZE`.
- Named data structures/types: `record_t`, `record_t`.
- Key runtime/library operations: `free`.

## Control Flow
The main flow in `foo_1, foo_2` uses `for` loops to drive induction-variable or buffer-bound reasoning, splits state with conditional guards before the interesting operation. Most checks are anchored immediately next to the relevant statement via `dg-warning`, `dg-message`, or analyzer builtins so GCC's testsuite can compare path facts against exact source locations.

## Dependencies
- Includes: `stdlib.h`.

## Integration Points
- Integrates with DejaGnu through `dg-additional-options`, `dg-require-effective-target`, `dg-skip-if`, `dg-warning`, so the file is validated by expected warnings, notes, bogus-diagnostic suppression, target gating, or extra compiler flags.
- The file also integrates with GCC's analyzer state machines by using real libc-style calls or realistic reduced reproducers instead of synthetic pseudo-operations.

## Risks
- Because the test encodes a previously tricky symbolic case, small changes in path pruning, region modeling, or diagnostic deduplication can flip the expected output.

## Test/Build Signals
- Directives present: `dg-additional-options`, `dg-require-effective-target`, `dg-skip-if`, `dg-warning`.
- Expected diagnostic themes include `'free' of '&bar' which points to memory on the stack`, `'free' of '& bar' which points to memory on the stack`, `'free' of '&bar' which points to memory not on the heap`, `'free' of '& bar' which points to memory not on the heap`.
- Target gating is part of the contract, so test pass/fail status depends on platform capabilities as well as analyzer output.
- Extra compiler options are injected directly from the source, which means reproducing failures requires honoring those file-local flags.
