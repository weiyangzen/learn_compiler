# Research: sources/cmake/Source/cmGetDirectoryPropertyCommand.cxx

## Purpose

This file implements `get_directory_property()`. It retrieves either a directory property or a variable definition from the current directory scope or from another directory that has already been processed.

## Important APIs And Data Structures

- `cmGetDirectoryPropertyCommand(args, status)`: command entry point.
- Local helper `StoreResult`: writes the retrieved `cmValue` into the caller's makefile scope.
- Uses `cmGlobalGenerator::FindMakefile` to resolve other directories.

## Control Flow

The command requires at least two arguments. It starts from the current makefile, optionally parses a leading `DIRECTORY <path>` selector, collapses relative paths against the current source directory, and resolves the corresponding `cmMakefile` through the global generator. If the directory is unknown, it reports a fatal command error explaining that the directory may be invalid or not processed yet.

After target directory resolution, the command either handles `DEFINITION <var>` specially by returning a directory variable definition, or treats the remaining token as a directory property name and copies that property into the caller's makefile variable.

## Dependencies

Depends on `cmExecutionStatus`, `cmGlobalGenerator`, `cmMakefile`, `cmSystemTools`, and `cmValue`.

## Integration Points

- Reads directory-scope state from `cmMakefile`.
- Cross-directory queries only work for directories already known to the `cmGlobalGenerator`.

## Risks

- Cross-directory lookups are order-sensitive; querying an unprocessed directory fails even if the path is valid.
- The command overloads `DEFINITION` versus property retrieval, so malformed argument ordering can change meaning.

## Test/Build Signals

- Good command tests cover current-directory property access, `DIRECTORY` path resolution, `DEFINITION` reads, missing trailing arguments, and unprocessed directory failures.
- The exact error message for missing directories is a visible regression surface.
