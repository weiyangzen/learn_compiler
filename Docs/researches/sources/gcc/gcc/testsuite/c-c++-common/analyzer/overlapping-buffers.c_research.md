# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/overlapping-buffers.c

## Purpose
Checks whether the analyzer detects overlapping source and destination regions in memory-copy style operations without confusing legitimate aliasing with UB.

## Important APIs and Data Structures
- Defined test entry points: `__attribute__`, `test_strcat_symbolic_1`, `test_strcpy_symbolic_1`, `test_memcpy_concrete_1`, `test_memcpy_symbolic_1`, `test_memcpy_nonintersecting_concrete_1`, `test_memcpy_nonintersecting_concrete_2`, `test_memcpy_intersecting_concrete_1`, `test_memcpy_intersecting_concrete_2`, `test_memcpy_intersecting_symbolic_1`.
- Key runtime/library operations: `strcat`, `memcpy`.

## Control Flow
The main flow in `__attribute__, test_strcat_symbolic_1, test_strcpy_symbolic_1, test_memcpy_concrete_1, test_memcpy_symbolic_1, test_memcpy_nonintersecting_concrete_1` uses `for` loops to drive induction-variable or buffer-bound reasoning. Most checks are anchored immediately next to the relevant statement via `dg-warning`, `dg-message`, or analyzer builtins so GCC's testsuite can compare path facts against exact source locations.

## Dependencies
- Includes: `string.h`.

## Integration Points
- Integrates with DejaGnu through `dg-warning`, `dg-bogus`, so the file is validated by expected warnings, notes, bogus-diagnostic suppression, target gating, or extra compiler flags.

## Risks
- Contains `xfail` expectations, which signals a known precision gap or unstable diagnostic detail that maintainers are intentionally carrying forward.
- Comments include TODO markers, so the file documents desired analyzer behavior that the current engine does not yet prove.

## Test/Build Signals
- Directives present: `dg-warning`, `dg-bogus`.
- Expected diagnostic themes include `overlapping buffers`, `overlapping buffers passed as`.
