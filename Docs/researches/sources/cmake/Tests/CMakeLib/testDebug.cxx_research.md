# Research: sources/cmake/Tests/CMakeLib/testDebug.cxx

## Purpose
Validates that the `CM_DBG` macro preserves values and types across several primitive and string-like expressions.

## Important APIs/Data Structures
- `CM_DBG` from `cmDebugTools.h`.
- Local `check(expr, value)` macro.

## Control Flow
- Rejects unexpected command-line arguments.
- Evaluates `CM_DBG` on booleans, integers, doubles, characters, string literals, `std::string`, and a boolean expression.
- Prints failures to `stderr` and returns a nonzero status if any value mismatch is observed.

## Dependencies
- Includes `cmDebugTools.h`, plus standard IO and string headers.

## Integration Points
- Protects debugging instrumentation expected to be transparent to the expressions it wraps.

## Risks
- Focuses on value equality, not side effects or formatting of any debug output the macro may produce elsewhere.
- The test assumes the macro can be used in expression contexts without changing type behavior materially.

## Test/Build Signals
- Aggregated in `CMakeLibTests`.
- Command-line arity check indicates it is expected to run with no extra arguments.
