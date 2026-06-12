# Research: sources/distcc/include_server/test_data/test_computed_includes/helper.c

## Purpose
Provides the reusable computed-include step for the small runnable fixtures in `test_computed_includes`. It centralizes the `#include INCL` pattern so multiple translation units can vary the macro value while sharing the same include logic.

## Important APIs/Data Structures
- Single preprocessor directive: `#include INCL`.
- No functions or data structures are defined locally; it relies on the including file to define macro `INCL`.

## Control Flow
The include is resolved during preprocessing after the parent translation unit sets `INCL` to a quoted header name. Once expanded, the chosen header contributes macro `MSG` that later drives `printf` output in the including source file.

## Dependencies
Depends on callers such as `src.c` and `srcA.c` defining `INCL`.
- Transitively depends on `incl.h` or `inclA.h` to provide `MSG`.

## Integration Points
Acts as a shared include fragment rather than a standalone compilation unit.
- It connects the computed-include mechanism to real C execution paths in the tiny `main` programs.

## Risks
The file only works when included from another source; compiling it alone would fail because `INCL` is undefined.
- This pattern is useful for tests because it separates macro-driven include resolution from the surrounding program, but static tooling may misclassify it as invalid or incomplete.

## Test/Build Signals
Strong computed-include fixture signal.
- The file is intentionally tiny and exists specifically to make multiple translation units exercise the same `#include INCL` path.
