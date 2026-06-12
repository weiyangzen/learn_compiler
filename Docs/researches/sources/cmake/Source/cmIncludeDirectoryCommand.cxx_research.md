# Research: sources/cmake/Source/cmIncludeDirectoryCommand.cxx

## Purpose
Implements `include_directories()`, normalizing loosely formatted input into ordered normal and system include directory sets.

## Important APIs/Data Structures
- `cmIncludeDirectoryCommand` parses `BEFORE`, `AFTER`, and `SYSTEM`.
- `GetIncludes` splits newline-packed arguments into separate directory candidates.
- `NormalizeInclude` trims whitespace, converts slashes, and prefixes relative paths with the current source directory unless they are generator expressions or false/off values.
- Uses `beforeIncludes`, `afterIncludes`, and `systemIncludes` collections to preserve semantics.

## Control Flow
The command chooses the insertion mode from the first token or `CMAKE_INCLUDE_DIRECTORIES_BEFORE`, then scans all remaining arguments. `SYSTEM` toggles a sticky state, empty strings are rejected, each payload is expanded through `GetIncludes`, and results are appended to the appropriate ordering bucket. Before-includes are reversed before insertion so repeated prepends preserve user order. Finally the makefile receives normal and system include directories separately.

## Dependencies
Depends on `cmMakefile`, `cmGeneratorExpression`, `cmSystemTools`, `cmStringAlgorithms`, `cmValue`, and `cmext/algorithm`.

## Integration Points
Feeds directory properties used later by target compilation and generator backends. Generator-expression detection prevents accidental path normalization of deferred expressions.

## Risks
`SYSTEM` remains active for all following arguments, so parser misunderstandings can silently mark too many directories as system. The newline-splitting cleanup is helpful but may mask badly structured caller input.

## Test/Build Signals
Behavior should be exercised with mixed ordering, embedded whitespace/newlines, off-values, and generator expressions. Build success alone does not check ordering semantics.
