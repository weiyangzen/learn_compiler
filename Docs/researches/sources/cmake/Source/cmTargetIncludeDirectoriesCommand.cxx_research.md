# Research: sources/cmake/Source/cmTargetIncludeDirectoriesCommand.cxx

## Purpose
Implements `target_include_directories(...)`, including path normalization, `BEFORE`/`AFTER` ordering, and `SYSTEM` handling.

## Important APIs/Data Structures
`TargetIncludeDirectoriesImpl` subclasses `cmTargetPropCommandBase`. `Join` resolves relative paths against the current source directory unless the item is already absolute or begins with a generator expression. `HandleDirectContent` uses `cmTarget::InsertInclude` and may call `AddSystemIncludeDirectories`. `HandleInterfaceContent` adds `INTERFACE_SYSTEM_INCLUDE_DIRECTORIES` when relevant.

## Control Flow
The command enables `PROCESS_BEFORE`, `PROCESS_AFTER`, and `PROCESS_SYSTEM` in the base parser. Direct entries are normalized and inserted at the requested position. If `SYSTEM` is present, it also computes a set of normalized directories and records them separately on the target. Interface entries follow the standard `INTERFACE_INCLUDE_DIRECTORIES` path and optionally append to `INTERFACE_SYSTEM_INCLUDE_DIRECTORIES`.

## Dependencies
Depends on `cmGeneratorExpression`, `cmSystemTools`, `cmTarget`, `cmListFileCache`, and the shared property-command base.

## Integration Points
Feeds both normal include-directory usage requirements and the system-include side channel that generators can use to emit warning-suppressed include flags.

## Risks
Relative-path normalization depends on the current source directory and treats expressions starting at column zero specially. The dual write path for `SYSTEM` means direct and interface semantics must stay aligned to avoid inconsistent generator output.

## Test/Build Signals
Tests should cover relative versus absolute paths, `BEFORE`/`AFTER`, `SYSTEM`, and interface propagation. Build success requires consistent interaction with `cmTarget` include entry storage.
