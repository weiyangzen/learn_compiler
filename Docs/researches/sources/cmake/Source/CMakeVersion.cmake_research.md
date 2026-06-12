# Research: sources/cmake/Source/CMakeVersion.cmake

## Purpose
Defines canonical CMake version variables and enriches development builds with git-derived suffixes and dirty-worktree state.

## Important APIs/Data Structures
- Core variables:
  `CMake_VERSION_MAJOR`,
  `CMake_VERSION_MINOR`,
  `CMake_VERSION_PATCH`,
  optional `CMake_VERSION_RC`,
  `CMake_VERSION_IS_DIRTY`,
  `CMake_VERSION`,
  `CMake_VERSION_IS_RELEASE`,
  `CMake_VERSION_SUFFIX`.
- Local helper macro `_git(...)` wraps `execute_process`.
- Temporary git metadata: `git_info`, `git_hash`, `git_subject`, `_git_out`.

## Control Flow
- Initializes the base semantic version string from version components, appending `-rcN` if present.
- Treats patch numbers below `20000000` as releases; date-style patch values mark development snapshots.
- Unless `CMake_VERSION_NO_GIT` is set, it tries to obtain commit information from `git archive` placeholders or by invoking Git in the source-tree parent.
- If commit info is found and the commit subject is not exactly `CMake <version>`, it appends `-g<hash>` to the version.
- If the working tree is available, it refreshes the index and uses `diff-index` to detect dirtiness, appending `-dirty` later if needed.
- If no git info is available for a non-release build, it falls back to `-git`.
- Finally it extracts any suffix after the first `-` into `CMake_VERSION_SUFFIX`.

## Dependencies
- Optionally depends on `find_package(Git QUIET)` and a real `.git` checkout.
- Uses `execute_process` and assumes the parent of `CMAKE_CURRENT_LIST_DIR` is the repository top level.

## Integration Points
- Included by packaging, source manifests, generated headers, and version/resource generation logic throughout the build.
- `CMake_VERSION_IS_RELEASE` and `CMake_VERSION_SUFFIX` let other files branch between release and development semantics.

## Risks
- Version semantics depend on the patch-number convention: date-like patch values are treated specially.
- Git subject matching is heuristic; unusual release-commit messages affect suffix generation.
- Dirty detection only runs when Git is available in a work tree.

## Test/Build Signals
- Successful inclusion populates version variables; there is no direct output unless downstream code surfaces them.
- Missing git simply produces a generic `-git` suffix for development snapshots.
