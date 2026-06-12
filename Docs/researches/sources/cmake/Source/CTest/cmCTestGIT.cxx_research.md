# Research: sources/cmake/Source/CTest/cmCTestGIT.cxx

## Purpose
Implements Git-backed update and revision parsing for CTest’s update/dashboard part on globally versioned trees.

## Important APIs/Data Structures
Key methods are `UpdateImpl()`, `UpdateInternal()`, `UpdateByFetchAndReset()`, `GetWorkingRevision()`, `FindGitDir()`, `FindTopDir()`, `LoadRevisions()`, and `LoadModifications()`. The nested parsers `OneLineParser`, `DiffParser`, and `CommitParser` translate git command output into `cmCTestGlobalVC::Revision`, `Change`, and modified-file state.

## Control Flow
The update path records the old revision, chooses a custom update command or the built-in `fetch` plus `reset --hard` flow, then synchronizes submodules with version-dependent recursive support. Revision loading pipes `git rev-list --reverse` into `git diff-tree --stdin --pretty=raw -z`, with `CommitParser` converting each commit plus diff section into calls to `DoRevision`. Modification loading separately refreshes the index and runs `git diff-index -z HEAD --` to record locally modified files.

## Dependencies
Depends on the `cmCTestVC` execution/parsing framework, `cmCTestGlobalVC` aggregation logic, `cmMakefile` for update options, `cmUVProcessChain` for the piped `rev-list | diff-tree` process chain, and filesystem/path helpers from `cmSystemTools`.

## Integration Points
This class plugs into the generic CTest update handler via the `cmCTestVC` hierarchy. It consumes variables like `CTEST_UPDATE_OPTIONS`, `CTEST_GIT_UPDATE_OPTIONS`, `CTEST_GIT_UPDATE_CUSTOM`, and `CTEST_GIT_INIT_SUBMODULES`, and feeds normalized revisions and file changes back to the shared XML-writing logic in `cmCTestGlobalVC`.

## Risks
The built-in update path uses `git reset --hard`, which is intentionally destructive to local changes when selected. Parser logic assumes specific raw git output formats, submodule behavior varies by git version, and path conversion on Windows/Cygwin is a portability hotspot.

## Test/Build Signals
Runtime logs print old/new revisions, command lines, and parser-discovered revisions, which are the main validation signals. Build correctness depends on matching the `cmCTestVC` parser API and on git command availability in the test environment.
