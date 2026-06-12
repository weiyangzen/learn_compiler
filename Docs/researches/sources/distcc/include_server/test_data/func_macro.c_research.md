# Research: sources/distcc/include_server/test_data/func_macro.c

## Purpose
Tests whether the include parser recognizes a function-like macro invocation in an `#include` operand.

## Important APIs/Data Structures
Single directive: `#include FINCLUDE(foo.h)`.

## Control Flow
The file immediately requests an include whose final spelling depends on a macro named `FINCLUDE`, presumably supplied externally.

## Dependencies
Depends on the surrounding test harness defining `FINCLUDE` and on the resulting expansion forming a valid include token sequence.

## Integration Points
This is a computed-include edge case for the include server’s macro-expansion logic.

## Risks
A parser that does not expand function-like macros in include directives will miss the dependency entirely.

## Test/Build Signals
The file is intentionally minimal so macro expansion success or failure is the only observed behavior.
