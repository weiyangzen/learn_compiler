# Research: sources/cmake/Source/cmIncludeRegularExpressionCommand.cxx

## Purpose
Implements `include_regular_expression()`, configuring makefile-level regex filters for included files and warning behavior.

## Important APIs/Data Structures
- `cmIncludeRegularExpressionCommand` is the only function.
- It delegates directly to `cmMakefile::SetIncludeRegularExpression` and optionally `SetComplainRegularExpression`.

## Control Flow
The function rejects zero arguments or more than two. With one argument it sets the include regex. With two it additionally sets the complain regex. Successful execution only mutates makefile state and returns.

## Dependencies
Depends only on `cmExecutionStatus` and `cmMakefile`.

## Integration Points
Acts as a thin setter around makefile state later consulted by include-scanning or dependency logic elsewhere in CMake.

## Risks
The implementation does no regex validation here, so invalid patterns are only caught downstream if the makefile consumer checks them. Because it mutates persistent makefile state, order of invocation matters.

## Test/Build Signals
Build risk is low. Useful runtime checks are argument-count validation and confirmation that later include processing observes the configured expressions.
