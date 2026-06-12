# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/pointer-comparison-pr125304-eq.c

## Purpose
Captures a null-dereference regression so the analyzer can prove when a pointer is definitely null, definitely non-null, or still path-dependent after prior guards.

## Important APIs and Data Structures
- Defined test entry points: `hide_from_optimizer`, `test_pointer_eq`, `test_nonempty_heap_allocs`, `test_maybe_empty_heap_allocs`, `test_one_past_end`, `test_string_literals`, `test_struct_pointers`, `test_union_pointers`.
- Named data structures/types: `coord`, `u`, `size_t`.
- Key runtime/library operations: `__builtin_malloc`, `__builtin_free`.
- Analyzer-only probes: `__analyzer_eval`.

## Control Flow
The main flow in `hide_from_optimizer, test_pointer_eq, test_nonempty_heap_allocs, test_maybe_empty_heap_allocs, test_one_past_end, test_string_literals` uses `for` loops to drive induction-variable or buffer-bound reasoning, splits state with conditional guards before the interesting operation. Most checks are anchored immediately next to the relevant statement via `dg-warning`, `dg-message`, or analyzer builtins so GCC's testsuite can compare path facts against exact source locations.

## Dependencies
- Includes: `analyzer-decls.h`.
- Relies on GCC's analyzer test declarations for helpers such as `__analyzer_eval`, `__analyzer_dump_exploded_nodes`, and related introspection hooks.

## Integration Points
- Integrates with DejaGnu through `dg-warning`, `dg-message`, `dg-bogus`, so the file is validated by expected warnings, notes, bogus-diagnostic suppression, target gating, or extra compiler flags.
- Analyzer integration is explicit through `__analyzer_eval`, which turns internal symbolic facts into testable textual output.
- The file also integrates with GCC's analyzer state machines by using real libc-style calls or realistic reduced reproducers instead of synthetic pseudo-operations.

## Risks
- Contains `xfail` expectations, which signals a known precision gap or unstable diagnostic detail that maintainers are intentionally carrying forward.
- Comments include TODO markers, so the file documents desired analyzer behavior that the current engine does not yet prove.
- Because the test encodes a previously tricky symbolic case, small changes in path pruning, region modeling, or diagnostic deduplication can flip the expected output.

## Test/Build Signals
- Directives present: `dg-warning`, `dg-message`, `dg-bogus`.
- Expected diagnostic themes include `TRUE`, `FALSE`, `UNKNOWN`.
