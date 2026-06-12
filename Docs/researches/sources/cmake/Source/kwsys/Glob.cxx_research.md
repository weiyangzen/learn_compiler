# Research: sources/cmake/Source/kwsys/Glob.cxx

## Purpose
`Glob.cxx` implements KWSys pathname globbing. It translates shell-style wildcard patterns into regular expressions, walks directory trees component-by-component, optionally recurses, optionally returns relative paths, and includes defensive handling for symlink cycles during recursive traversal.

## Important APIs/Data Structures
- `GlobInternals`:
- `Files`: collected match results;
- `Expressions`: compiled regular expressions for each path component.
- `Glob` state fields referenced here:
- `Recurse`, `Relative`, `RecurseThroughSymlinks`, `FollowedSymlinkCount`, `ListDirs`, `RecurseListDirs`, `VisitedSymlinks`.
- Major methods:
- `PatternToRegex`;
- `FindFiles`;
- `ProcessDirectory`;
- `RecurseDirectory`;
- `AddExpression`, `SetRelative`, `GetRelative`, `AddFile`, `GetFiles`.
- `GlobMessages` and `Message(...)` are used to surface warnings, errors, and cyclic-recursion notices.

## Control Flow
- `PatternToRegex` incrementally converts a glob component into a regex:
- `*` becomes `[^/]*`;
- `?` becomes `[^/]`;
- bracket expressions are preserved with regex-appropriate escaping and `!` complement conversion;
- other non-alphanumeric characters are escaped;
- case may be normalized on case-insensitive platforms.
- `FindFiles`:
- clears prior expressions and matches;
- makes the input absolute if needed;
- identifies the non-pattern prefix that can be skipped directly;
- splits the remaining path into slash-separated glob components;
- compiles each component regex;
- starts traversal from the resolved root/prefix.
- `ProcessDirectory` lists one directory, matches the current path component, and either descends to the next component or records a final match.
- If `Recurse` is enabled for the last component, `RecurseDirectory` performs deep traversal.
- `RecurseDirectory` loads a directory, visits entries, descends into subdirectories, optionally follows symlinks, and tracks canonical paths in `VisitedSymlinks` to prevent infinite cycles. When a cycle is detected it emits a `cyclicRecursion` message instead of descending forever.
- `AddFile` rewrites absolute matches to relative paths when `Relative` is configured.

## Dependencies
- `Directory.hxx` for directory enumeration.
- `RegularExpression.hxx` for compiled matching.
- `SystemTools.hxx` for path normalization, lowercasing, relative-path conversion, full-path detection, current working directory lookup, and canonical-path lookup.
- `String.h` for character utilities.

## Integration Points
- Useful anywhere CMake/KWSys needs portable file pattern expansion beyond a shell-dependent glob.
- Builds directly on `Directory` and `SystemTools`, so it is part of the higher-level filesystem utility stack in KWSys.
- Message reporting lets callers decide whether to surface traversal issues or treat them as soft warnings.

## Risks
- Recursive symlink handling is intentionally permissive by default for backward compatibility, which increases the chance of surprising traversal breadth or duplicate work.
- Matching is component-oriented rather than arbitrary full-path regex matching; callers must understand the slash semantics.
- Case-insensitive behavior is platform-conditioned at compile time, so the same pattern may match differently across OSes.
- Very large recursive traversals can be expensive because matches are accumulated in memory and each component uses regex matching.

## Test/Build Signals
- KWSys includes dedicated glob-related functionality and likely relies on filesystem tests covering wildcard syntax, recursion, relative output, and symlink cycles.
- Cross-platform runtime tests are important because network paths, case handling, and symlink behavior vary by platform.
- Successful integration also depends on `Directory`, `RegularExpression`, and `SystemTools` behaving consistently with Glob’s assumptions.
