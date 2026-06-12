# Research: sources/cmake/Modules/CheckPrototypeDefinition.cmake

## Purpose
Checks whether a function prototype matches a caller-specified declaration by compiling a generated source that includes the target header and compares the expected signature.

## Important APIs/Data Structures
Public API: `function(check_prototype_definition _FUNCTION _PROTOTYPE _RETURN _HEADER _VARIABLE)`. Important data include the generated `CHECK_PROTOTYPE_DEFINITION_CONTENT`, optional link and library additions derived from `CMAKE_REQUIRED_*`, and the target result cache variable.

## Control Flow
The function synthesizes a source snippet containing the requested header, expected return type, and expected prototype, then runs a compile probe with the current required flags, definitions, include directories, link options, libraries, and link directories. It caches the outcome and logs the result.

## Dependencies
It depends on an enabled C or C++ compiler context appropriate for the header being tested, plus any caller-provided required includes or libraries needed to make the header usable.

## Integration Points
This module is used when projects need more than symbol presence and must confirm exact declaration shape, usually for portability shims around libc or OS APIs.

## Risks
Prototype checks are sensitive to calling-convention macros, feature-test macros, and typedef differences. A negative result can reflect header environment rather than true absence of the API.

## Test/Build Signals
The cache variable produced by the compile probe is the main signal, supported by configure-log status messages.
