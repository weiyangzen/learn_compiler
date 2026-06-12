# Research: sources/cmake/Source/cmStatePrivate.h
## Purpose
Holds the internal node structures that back `cmState`, `cmStateSnapshot`, and `cmStateDirectory`.

## Important APIs/Data Structures
`SnapshotDataType` tracks parent links, policy/diagnostic stack iterators, snapshot kind, unwind state, execution file, directory node, variable tree nodes, and list-property cursor positions. `PolicyStackEntry` and `DiagnosticStackEntry` extend their respective maps with a `Weak` flag. `BuildsystemDirectoryStateType` stores directory paths, list properties, target-name lists, project/package state, properties, and child snapshots.

## Control Flow
There are no algorithms here, but these structs encode the bookkeeping that the implementation mutates when entering or leaving scopes and directories.

## Dependencies
Depends on definitions, diagnostics, list-file cache types, package state, policies, property maps, state snapshot types, and linked-tree iterators.

## Integration Points
This header is shared by `cmState`, `cmStateSnapshot`, and `cmStateDirectory` to keep their iterators and payload layouts aligned.

## Risks
The internal data model is tightly coupled: many fields must move together for scope traversal to stay correct. Because these are exposed across multiple implementation files, even small layout or invariant changes can have wide impact.

## Test/Build Signals
The strongest signal is successful compilation of all state-management files against the same internal layout. Runtime confidence comes from snapshot/policy/diagnostic scope tests rather than anything in this header itself.
