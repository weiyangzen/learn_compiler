# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/infoleak-2.c

## Purpose
- Exercises GCC analyzer infoleak diagnostics for copying partially initialized stack data to user space via `copy_to_user`.
- This file focuses on wording coverage for singular and plural bits, bytes, fields, and padding diagnostics.

## Important APIs/Data Structures
- Important APIs are `copy_to_user` from `test-uaccess.h`, `memset`, and the local aggregate types whose initialization status is deliberately varied.
- Inline `dg-warning`, `dg-message`, and `dg-bogus` directives encode both the top-level warning and the analyzer's explanation of which bytes or fields are uninitialized.

## Control Flow
- Compilation under `-fanalyzer` tracks which bytes or bits of each stack object are initialized before a `copy_to_user` call.
- The analyzer should stay silent for safe zero-initialized copies and emit a warning plus explanatory notes for partially initialized ones.

## Dependencies
- Depends on the analyzer effective target and the testsuite helper declarations in `test-uaccess.h`.
- `infoleak-2.c` also depends on target layout assumptions and explicitly skips packed-layout targets.

## Integration Points
- These files integrate directly with the analyzer rather than with a plugin companion.
- They are also regression tests for note wording, not just for the presence of a warning.

## Risks
- Layout-sensitive tests can fail on targets with different padding or bitfield packing.
- Because exact note phrasing and counts are asserted, wording improvements still require synchronized test updates.

## Test/Build Signals
- Both compile with `-fanalyzer` and require the analyzer effective target; `infoleak-2.c` also has a packed-layout skip guard.
- Success requires the analyzer to distinguish safe initialized copies from unsafe partially initialized copies and to report the expected byte or bit counts.
