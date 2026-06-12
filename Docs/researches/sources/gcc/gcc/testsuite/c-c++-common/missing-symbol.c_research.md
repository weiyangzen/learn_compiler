# Research: sources/gcc/gcc/testsuite/c-c++-common/missing-symbol.c

## Purpose
This diagnostics test drives GCC error reporting in `missing-symbol.c`. The source is intentionally malformed so the testsuite can match exact caret notes, include-stack output, or fix-it-oriented messages.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `missing_close_paren_in_switch`, `missing_close_paren_in_if`, `missing_colon_in_ternary`.
- External interfaces the file depends on: `foo`, `bar`.

## Control Flow
The source is split across 3 functions (missing_close_paren_in_switch, missing_close_paren_in_if, missing_colon_in_ternary), each modeling a separate test case or helper path. Conditional branches appear 2 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape. The test uses 5 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- Compilation flags pinned by the test: `-fdiagnostics-show-caret -Wno-return-type`.
- Link-time or runtime symbols expected from elsewhere: `foo`, `bar`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `12: expected '\\)' before '.' token`, `1: expected`, `16: expected '\\)' before '.' token`, `6: to match this '\\('`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.

## Test/Build Signals
- Pinned build flags: `-fdiagnostics-show-caret -Wno-return-type`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.
