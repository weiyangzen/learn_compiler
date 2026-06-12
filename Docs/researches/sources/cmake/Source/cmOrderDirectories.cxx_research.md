# Research: sources/cmake/Source/cmOrderDirectories.cxx

## Purpose

`cmOrderDirectories.cxx` computes a safe ordering of directories for runtime-path or link-path style search lists. Given user directories, language runtime directories, explicit linked libraries, and runtime libraries with SONAME information, it builds a constraint graph describing which directories must appear before others to avoid an unintended library being found first.

## Important APIs and Data Structures

The main public implementation is `cmOrderDirectories`, which stores:

- raw directory inputs (`UserDirectories`, `LanguageDirectories`, `ImplicitDirectories`)
- emitted constraint objects (`ConstraintEntries`, `ImplicitDirEntries`)
- the resulting `OrderedDirectories`
- graph data (`OriginalDirectories`, `DirectoryIndex`, `ConflictGraph`, `DirectoryVisited`)
- symlink-normalization cache `RealPaths`

Constraint detection is factored into private helper classes:

- `cmOrderDirectoriesConstraint` parses a full library path into directory/file components and can add ordering constraints against other directories
- `cmOrderDirectoriesConstraintSOName` models runtime-library conflicts using a SONAME or a guessed SONAME
- `cmOrderDirectoriesConstraintLibrary` models link-library conflicts and can also probe alternate link extensions via `LinkExtensions` plus `RemoveLibraryExtension`

The graph edge payload `ConflictPair = std::pair<int, int>` records both the predecessor directory index and the constraint entry that justified it.

## Control Flow

`GetOrderedDirectories()` is lazy. On first call it marks the computation as done and runs:

1. `CollectOriginalDirectories()` to gather user directories first, then directories that own constrained libraries, then language runtime directories
2. `FindConflicts()` to build adjacency lists describing which directories must precede others
3. `OrderDirectories()` to depth-first traverse the graph and emit directories after their required predecessors

Conflict discovery works by asking each constraint entry to compare its intended directory against every original directory. If another directory may contain the same SONAME or link library name, an ordering edge is added. Implicit directories are handled specially: they do not participate in explicit ordering, but `FindImplicitConflicts()` warns if a library placed in an implicit directory could be shadowed by explicit directories.

`VisitDirectory()` performs DFS using `WalkId` stamps to detect cycles. If it encounters a node already visited in the current DFS, `DiagnoseCycle()` emits a warning with the full graph explanation and continues, preserving a best-effort directory order.

## Dependencies

The file depends on `cmGeneratorTarget` and `cmGlobalGenerator` for diagnostic context and directory content lookup, `cmSystemTools` for filesystem probing and symlink resolution, `cmsys::RegularExpression` for framework and extension parsing, and the global `cmake` instance for warnings.

## Integration Points

This logic feeds any CMake component that needs a safe ordered directory list for runtime or link search behavior. It interacts with the global generator's directory-content cache, target backtraces for diagnostics, and target link/runtime metadata that supplies the library paths and SONAMEs. The `Purpose` string is carried through warnings so callers can reuse the same engine for distinct directory-ordering tasks.

## Risks

The algorithm is intentionally conservative and warning-heavy. It relies on filesystem existence checks, generated-file directory-content caches, SONAME guessing, regex-based framework parsing, and symlink-normalized path comparisons, so unusual platform or generator behavior can change the graph. Cycles are not fatal; the code warns and still produces an order, which means downstream behavior in pathological cases is only best effort. Another subtle area is implicit directory handling: those directories are excluded from explicit ordering but still participate in shadowing diagnostics.

## Test/Build Signals

Useful signals include stable preservation of user-directory order when unconstrained, added ordering when conflicting libraries exist, warnings for conflicts with implicit directories, and cycle diagnostics that name the involved directories and libraries. Framework paths, alternate library extensions, and symlinked directories are particularly important regression cases because the code has dedicated logic for each.
