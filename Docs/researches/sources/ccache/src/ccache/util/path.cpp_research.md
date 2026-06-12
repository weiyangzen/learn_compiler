# Research: sources/ccache/src/ccache/util/path.cpp
## Purpose
`path.cpp` implements the cross-platform path semantics declared in `path.hpp`, especially around preserving user-facing CWD paths, relative-path generation, and prefix checks.

## Important APIs/Data Structures
Core functions are `apparent_cwd`, `lexically_normal`, `make_relative_path`, and both `path_starts_with` overloads. The local helper `lexically_relative_case_aware` handles Windows case folding before lexical comparison.

## Control Flow
`apparent_cwd` uses `$PWD` when it resolves to the same inode as the actual cwd, preserving symlink-rich user-visible paths. `make_relative_path` normalizes the target, backs up to the closest existing ancestor when needed, generates candidates relative to `dir1` and `dir2`, sorts them by shortest string length, and verifies them with `fs::equivalent` before accepting one. `path_starts_with` normalizes and case-folds on Windows, then compares path component iterators.

## Dependencies
It depends on `direntry.hpp`, `filesystem.hpp`, `format.hpp`, and `string.hpp`, plus standard algorithms. `util::pstr` is used for length-aware path sorting.

## Integration Points
This module is central to command/path rewriting, cache path comparisons, and any logic that needs to decide whether one path is rooted under another in a user-expected way.

## Risks
Windows case folding is an intentional heuristic and may be wrong on case-sensitive Windows filesystems. `make_relative_path` can fall back to the original absolute path if verification fails, so callers must be prepared for mixed relative/absolute outcomes.

## Test/Build Signals
Cross-platform behavior is the main signal: inode-based `$PWD` validation, normalization of trailing slashes, and prefix checks across case differences are all behavior worth exercising.
