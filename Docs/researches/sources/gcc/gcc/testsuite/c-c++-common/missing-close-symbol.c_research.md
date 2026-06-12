# Research: sources/gcc/gcc/testsuite/c-c++-common/missing-close-symbol.c

## Purpose
This diagnostics test drives GCC error reporting in `missing-close-symbol.c`. The source is intentionally malformed so the testsuite can match exact caret notes, include-stack output, or fix-it-oriented messages.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `test_static_assert_same_line`, `test_static_assert_different_line`.

## Control Flow
The source is split across 2 functions (test_static_assert_same_line, test_static_assert_different_line), each modeling a separate test case or helper path.

## Dependencies
- Compilation flags pinned by the test: `-fdiagnostics-show-caret`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `expected '\\)' before ';' token`, `to match this '\\('`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.

## Test/Build Signals
- Pinned build flags: `-fdiagnostics-show-caret`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.
