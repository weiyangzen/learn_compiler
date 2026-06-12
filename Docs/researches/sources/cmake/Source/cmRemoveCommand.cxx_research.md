# Research: sources/cmake/Source/cmRemoveCommand.cxx

## Purpose
Implements the legacy `remove()` CMake command that deletes selected entries from a list-valued variable.

## Important APIs/data structures
The only API is `cmRemoveCommand(std::vector<std::string> const&, cmExecutionStatus&)`. It uses `cmValue` for variable lookup and `cmList` for semicolon-list expansion.

## Control flow
The command returns early for empty arguments or an undefined variable. Otherwise it reads the current variable value, expands both the stored value and the removal arguments as `cmList`s, performs a nested equality check to filter removed elements, rebuilds a semicolon-separated string, and writes it back with `cmMakefile::AddDefinition`.

## Dependencies
Depends on `cmExecutionStatus` to reach the active `cmMakefile`, `cmList` for list semantics, and `cmValue` for nullable lookups.

## Integration points
Acts as a command handler in the CMake language interpreter and mutates normal makefile variable definitions.

## Risks
The implementation is quadratic in the number of list items because it does a nested scan for each element. It overwrites the variable with an empty string rather than removing the definition when all items are filtered out, which preserves a different state than “undefined”.

## Test/build signals
No local assertions or tests are referenced here; validation is implied to come from command-level language tests elsewhere in the CMake suite.
