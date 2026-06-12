# Research: sources/cmake/Modules/CheckVariableExists.cmake

## Purpose
Implements a compile-and-link probe that checks whether a named C variable symbol is available under the current header and library context.

## Important APIs/Data Structures
Public API: `macro(CHECK_VARIABLE_EXISTS VAR VARIABLE)`. Important data include `MACRO_CHECK_VARIABLE_DEFINITIONS`, optional required link options/libraries/directories, and the companion probe payload `CheckVariableExists.c`.

## Control Flow
When the result variable is not already defined, the macro constructs a test context from `CMAKE_REQUIRED_*`, points `try_compile()` at the shared probe source while defining the target variable name, and caches success or failure. It reports status messages unless quiet mode is enabled.

## Dependencies
The module depends on an enabled C-like language, on the companion source file `CheckVariableExists.c`, and on caller-specified include or library state when the symbol is not in default headers or libraries.

## Integration Points
Projects use it for configure-time discovery of global variables or constants exposed as actual symbols by system libraries.

## Risks
Like the function-existence probe, this check is only as good as its synthetic context. Header macros or inline constants will not be detected if no actual linkable symbol exists.

## Test/Build Signals
The resulting cache variable and the success of the underlying `try_compile()` link step are the main signals.
