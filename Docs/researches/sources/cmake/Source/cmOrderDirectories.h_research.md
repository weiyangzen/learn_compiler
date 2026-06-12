# Research: sources/cmake/Source/cmOrderDirectories.h

## Purpose

`cmOrderDirectories.h` declares the class that computes a safe directory ordering for link-time or runtime library search paths. It exposes a small public API for feeding in directory and library information while hiding the constraint graph and cycle-detection machinery used to produce the final ordered list.

## Important APIs and Data Structures

The public API consists of:

- constructor/destructor
- `AddRuntimeLibrary`
- `AddLinkLibrary`
- `AddUserDirectories`
- `AddLanguageDirectories`
- `SetImplicitDirectories`
- `SetLinkExtensionInfo`
- `GetOrderedDirectories`

The internal state declared here is important because it reveals the algorithm's model:

- `ConstraintEntries` and `ImplicitDirEntries` hold polymorphic conflict detectors
- `OriginalDirectories`, `DirectoryIndex`, `ConflictGraph`, `DirectoryVisited` hold the graph representation
- `EmittedConstraintSOName` and `EmittedConstraintLibrary` deduplicate inputs
- `RealPaths` caches resolved paths for symlink-aware comparisons

The nested `ConflictPair` and `ConflictList` types show that edges carry both the predecessor directory and the constraint entry that justified the edge, which is later used for diagnostics.

## Control Flow

The declaration suggests a classic "feed inputs, then evaluate once" workflow:

1. callers add libraries and directories
2. optional setters provide implicit-directory and extension-parsing context
3. `GetOrderedDirectories()` triggers lazy computation exactly once

Private helpers `CollectOriginalDirectories`, `FindConflicts`, `FindImplicitConflicts`, `OrderDirectories`, `VisitDirectory`, and `DiagnoseCycle` indicate that the result is produced by building a conflict graph and performing a DFS-based topological ordering with cycle diagnosis.

## Dependencies

The header depends on standard containers, `cmsys::RegularExpression`, and forward declarations of `cmGeneratorTarget`, `cmGlobalGenerator`, and `cmOrderDirectoriesConstraint`. It deliberately keeps the constraint implementations opaque.

## Integration Points

This class is a reusable service for generator code that needs deterministic, diagnostic-rich directory ordering. The `purpose` string in the constructor lets multiple callers reuse the same engine while producing context-specific warnings. Friendship with the constraint classes formalizes that the implementation is split between the public ordering engine and private per-library conflict detectors.

## Risks

The internal state is large enough that partial initialization is a real concern: callers must provide link extension info before adding link libraries, and they should set implicit directories if they want shadowing diagnostics to behave correctly. Because the computation is cached after first use, mutating inputs after `GetOrderedDirectories()` would not automatically recompute the order.

## Test/Build Signals

The key signals are lazy evaluation correctness, deduplication of repeated library inputs, accurate cycle/conflict diagnostics, and stable ordering of unconstrained directories. Tests should also verify that implicit-directory handling and extension-based conflict detection are only active when the corresponding setup APIs have been used.
