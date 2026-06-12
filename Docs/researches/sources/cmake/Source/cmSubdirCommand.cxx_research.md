# Research: sources/cmake/Source/cmSubdirCommand.cxx

## Purpose
`cmSubdirCommand.cxx` implements the legacy `subdirs(...)` CMake command. It resolves each argument as a source directory, derives a binary directory, and registers the child directory with the active `cmMakefile`.

## Important APIs/Data Structures
- `bool cmSubdirCommand(std::vector<std::string> const&, cmExecutionStatus&)`: sole implementation entrypoint.
- `cmExecutionStatus::GetMakefile()`: provides the active `cmMakefile`.
- `cmMakefile` APIs used:
  - `GetCurrentSourceDirectory()`
  - `GetCurrentBinaryDirectory()`
  - `AddSubDirectory(...)`
- `cmSystemTools` helpers:
  - `FileIsDirectory(...)`
  - `GetFilenameName(...)`

## Control Flow
- Rejects an empty argument list immediately.
- Iterates every token in order.
- Recognizes two special tokens:
  - `EXCLUDE_FROM_ALL`: toggles a flag used for subsequent `AddSubDirectory` calls.
  - `PREORDER`: explicitly ignored for compatibility.
- For ordinary tokens:
  - first tries `<current-source-dir>/<token>` as a relative source directory,
  - if that exists, uses the same relative suffix under the current binary directory,
  - otherwise, if the token itself is an existing directory, treats it as a full source path and derives the binary directory from its basename,
  - otherwise reports an error and keeps processing remaining arguments, with the final result set to failure.

## Dependencies
- `cmExecutionStatus`, `cmMakefile`, `cmStringAlgorithms`, and `cmSystemTools`.
- No complex local data structures beyond booleans and temporary path strings.

## Integration Points
- Adds discovered subdirectories directly into the current makefile's directory processing graph.
- Relies on filesystem state at configure time through `cmSystemTools::FileIsDirectory`.
- The `excludeFromAll` flag influences how the generated directory participates in the default build target.
- The command preserves old `PREORDER` syntax but ignores its semantics, highlighting compatibility maintenance with older CMake scripts.

## Risks
- Relative and absolute path handling produce different binary directory derivation rules; absolute paths collapse to a basename-only binary directory, which can create collisions for similarly named directories.
- The `excludeFromAll` flag is sticky for later arguments in the same call, matching the current implementation but potentially surprising to readers expecting per-directory options.
- The command continues after an invalid directory and returns aggregate failure, so partial graph mutation is possible before the caller sees the error.
- This is legacy behavior; compatibility expectations likely constrain cleanup or redesign.

## Test/Build Signals
- No feature guards or platform branches appear here, so behavior is expected to be stable across builds aside from filesystem semantics.
- The file is a good candidate for integration tests that validate relative vs absolute path handling and sticky `EXCLUDE_FROM_ALL` behavior.
- Diagnostics are assembled in this file, so exact error text may be part of script-level regression coverage.
