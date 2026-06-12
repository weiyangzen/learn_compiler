# Research: sources/dtc/scripts/setlocalversion

## Purpose
Generates an extra local version suffix for non-release trees by interrogating the current Git checkout. It is a small release-metadata helper rather than a compiler/runtime component.

## Important APIs/Data Structures
- Shell function `usage()` is the only named local API.
- External commands are the real interface surface: `git rev-parse`, `git name-rev --tags`, `git diff-index`, `grep`, `cut`, and `printf` decide whether to emit `-g<sha>` and/or `-dirty`.
- There are no persistent data structures; state lives in shell variables such as `head` and the optional source-tree argument.

## Control Flow
- Changes directory to the provided source tree or `.` and exits through `usage()` if that fails.
- Checks whether `HEAD` resolves in Git; if not, the script emits nothing and exits successfully.
- If `HEAD` is not on a release tag, prints a short hash suffix, then appends `-dirty` when `git diff-index HEAD` reports uncommitted changes.

## Dependencies
- Requires a working shell plus Git command availability.
- Its behavior depends on repository metadata, tag naming, and index/worktree state rather than source contents.

## Integration Points
- Consumed as a build/version helper; it is not registered as a standalone test in the listed test harness files.
- Its output is designed to be concatenated into a version string by callers outside this file.

## Risks
- The heuristic distinguishes release vs. non-release trees via `git name-rev --tags`, so unusual tag layouts can change suffix behavior.
- Dirty-state detection is index-based; caller expectations can diverge if ignored/untracked-file semantics matter.

## Test/Build Signals
- project support file rather than a standalone test.
- No dedicated signal in the listed test harness is visible here; behavior is validated indirectly by consumers.
