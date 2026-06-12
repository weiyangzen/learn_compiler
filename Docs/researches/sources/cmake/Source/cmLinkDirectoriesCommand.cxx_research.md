# Research: sources/cmake/Source/cmLinkDirectoriesCommand.cxx

## Purpose
Implements the `link_directories()` command by normalizing directory arguments, honoring `BEFORE`/`AFTER`, and appending the result to the current makefile's link-directory property.

## Important APIs/Data Structures
- `cmLinkDirectoriesCommand(args, status)` parses ordering keywords and accumulates directories.
- Helper `AddLinkDir(...)` normalizes slashes and resolves relative paths against `GetCurrentSourceDirectory()` unless the argument is absolute or starts with a generator expression.

## Control Flow
The command returns success on empty input. Otherwise it seeds the ordering flag from `CMAKE_LINK_DIRECTORIES_BEFORE`, optionally overrides it with `BEFORE` or `AFTER`, normalizes every remaining argument, and writes the semicolon-joined list through `mf.AddLinkDirectory(...)`.

## Dependencies
Depends on `cmExecutionStatus`, `cmMakefile`, `cmGeneratorExpression`, `cmList`, `cmStringAlgorithms`, and `cmSystemTools`.

## Integration Points
It mutates directory-level state later consumed by link-line computation and target generation.

## Risks
Relative-path resolution is source-directory based, which may surprise callers expecting binary-directory semantics. Generator expressions bypass path absolutization.

## Test/Build Signals
Useful tests cover `BEFORE`/`AFTER`, default ordering from `CMAKE_LINK_DIRECTORIES_BEFORE`, relative path resolution, and generator-expression passthrough.
