# Research: sources/cmake/Source/cmStateTypes.h
## Purpose
Defines the small enums and enum sets that describe snapshot kinds, command kinds, target kinds, cache entry kinds, artifact kinds, and trace output kinds used across CMake state management.

## Important APIs/Data Structures
Key types are `SnapshotType`, `SnapshotUnwindType`, `SnapshotUnwindState`, `CommandType`, `TargetType`, `TargetDomain` with `TargetDomainSet`, `CacheEntryType`, `ArtifactType`, `IntermediateDirKind`, and `cmTraceEnums::TraceOutputFormat`.

## Control Flow
This is a pure type-contract header. Control flow appears elsewhere where these enums are switched on or stored.

## Dependencies
Depends on `cmext/enum_set` and the linked-tree iterator alias used to define `cmStateDetail::PositionType`.

## Integration Points
These enums are the common vocabulary shared by `cmState`, `cmStateSnapshot`, target lookup code, cache parsing, and trace formatting.

## Risks
The comment on `TargetType` explicitly warns that ordering assumptions exist elsewhere, so adding or reordering values is risky. Because these enums are cross-cutting, any contract change can ripple through serialization, switches, and persistence logic.

## Test/Build Signals
Compilation is the main safety net here; downstream switch exhaustiveness and enum-set construction catch some mismatches, but semantic compatibility requires broader integration testing.
