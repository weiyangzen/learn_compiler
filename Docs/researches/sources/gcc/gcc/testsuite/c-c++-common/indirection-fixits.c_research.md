# Research: sources/gcc/gcc/testsuite/c-c++-common/indirection-fixits.c

## Purpose
This diagnostics test drives GCC error reporting in `indirection-fixits.c`. The source is intentionally malformed so the testsuite can match exact caret notes, include-stack output, or fix-it-oriented messages.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `test_1`, `test_2`, `test_3`, `test_4`, `test_5`, `test_6`, `test_7`, `test_8`, `test_9`, `test_10`, ....
- User-defined types and data shapes: `typedef_int_t`, `enum foo`.
- Global state/declarations that carry the test condition: `int ivar`, `char cvar`, `int *int_ptr`, `char *char_ptr`, `typedef int typedef_int_t`.

## Control Flow
The source is split across 14 functions (test_1, test_2, test_3, test_4, test_5, test_6...), each modeling a separate test case or helper path.

## Dependencies
- Compilation flags pinned by the test: `-fdiagnostics-show-caret`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as ``, `possible fix: take the address with '&'`, `possible fix: dereference with '*'`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.

## Test/Build Signals
- Pinned build flags: `-fdiagnostics-show-caret`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.
