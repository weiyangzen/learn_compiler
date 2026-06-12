# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/pattern-test-1.c

## Purpose
Captures a null-dereference regression so the analyzer can prove when a pointer is definitely null, definitely non-null, or still path-dependent after prior guards.

## Important APIs and Data Structures
- Defined test entry points: `test1`, `test_2`.

## Control Flow
The main flow in `test1, test_2` splits state with conditional guards before the interesting operation. Most checks are anchored immediately next to the relevant statement via `dg-warning`, `dg-message`, or analyzer builtins so GCC's testsuite can compare path facts against exact source locations.

## Dependencies
- Includes: `stdlib.h`.
- External interfaces under test: `foo`, `bar`.

## Integration Points
- Integrates with DejaGnu through `dg-additional-options`, `dg-warning`, `dg-line`, so the file is validated by expected warnings, notes, bogus-diagnostic suppression, target gating, or extra compiler flags.
- The file also integrates with GCC's analyzer state machines by using real libc-style calls or realistic reduced reproducers instead of synthetic pseudo-operations.

## Risks
- Because the test encodes a previously tricky symbolic case, small changes in path pruning, region modeling, or diagnostic deduplication can flip the expected output.

## Test/Build Signals
- Directives present: `dg-additional-options`, `dg-warning`, `dg-line`.
- Expected diagnostic themes include `pattern match on 'ptr != 0'`, `pattern match on 'ptr == 0'`, `pattern match on 'p == 0'`, `pattern match on 'q == 0'`, `pattern match on 'p != 0'`.
- Extra compiler options are injected directly from the source, which means reproducing failures requires honoring those file-local flags.
