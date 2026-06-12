# Research: sources/cmake/Source/cmLinkLibrariesCommand.cxx

## Purpose
Implements the legacy `link_libraries()` command by appending raw link items and optional `debug`/`optimized` qualifiers to the current makefile's `LINK_LIBRARIES` property.

## Important APIs/Data Structures
- `cmLinkLibrariesCommand(args, status)` is the only API.
- It writes directly through `cmMakefile::AppendProperty("LINK_LIBRARIES", ...)`.

## Control Flow
The command returns immediately on empty input. Otherwise it iterates the arguments, treating `debug` and `optimized` as prefixes that must be followed by another token. It appends the qualifier token itself and then appends the following library name, preserving the legacy property encoding.

## Dependencies
Depends on `cmExecutionStatus` and `cmMakefile`.

## Integration Points
This command feeds directory-level link libraries that later participate in target link computation.

## Risks
The encoding is stringly typed and legacy; qualifiers are stored as literal property elements, so downstream code must interpret them consistently. Missing library names after a qualifier are immediate errors.

## Test/Build Signals
Tests should cover empty invocation, qualifier parsing, error handling, and final property ordering.
