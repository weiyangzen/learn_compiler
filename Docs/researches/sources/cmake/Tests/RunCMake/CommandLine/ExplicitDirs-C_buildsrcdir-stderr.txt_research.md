# Research: sources/cmake/Tests/RunCMake/CommandLine/ExplicitDirs-C_buildsrcdir-stderr.txt

## Purpose
This file is a golden-output fixture for the `ExplicitDirs-C_buildsrcdir` case in `CommandLine`. It records the expected process status, stdout, or stderr shape that the harness compares against after running the paired command.

## Important APIs/Data Structures
The primary data structure is the raw text payload itself, with about 9 lines and 8 non-empty lines. Representative content starts with `initial-cache\.txt: CMAKE_SOURCE_DIR: .*/C_buildsrcdir/src; initial-cache\.txt: CMAKE_BINARY_DIR: .*/ExplicitDirs-build/DummyBuildDir; PreLoad\.cmake: CMAKE_SOURCE_DIR: .*/C_builds`. Filename suffixes such as `-stdout`, `-stderr`, and `-result` are significant APIs in the RunCMake harness because they determine how the comparison is applied.

## Control Flow
The file has no executable control flow of its own. The surrounding flow is: the harness runs the `ExplicitDirs-C_buildsrcdir` case, captures process outputs, and compares the captured stream associated with `expected_stderr` against this file. As a result, any line-order or whitespace change may alter the test outcome.

## Dependencies
It depends on the companion case files `sources/cmake/Tests/RunCMake/CommandLine/ExplicitDirs-C_buildsrcdir.cmake`, `sources/cmake/Tests/RunCMake/CommandLine/RunCMakeTest.cmake`. The content is also implicitly coupled to platform, generator, locale, or external-tool wording whenever those factors influence emitted diagnostics.

## Integration Points
This file participates in the `CommandLine` RunCMake suite, covering core `cmake` command-line parsing, `--build`/`--install` frontends, tracing, environment handling, version JSON, and `-E` helper subcommands. Companion fixtures in the same directory include `sources/cmake/Tests/RunCMake/CommandLine/ExplicitDirs-C_buildsrcdir.cmake`, `sources/cmake/Tests/RunCMake/CommandLine/RunCMakeTest.cmake`. Golden text files are the comparison boundary between the harness and user-visible behavior, so they preserve the external contract instead of internal implementation details.

## Risks
Text fixtures are prone to churn when diagnostics, path formatting, or platform-specific wording changes, even if the underlying feature still works correctly. If a fixture becomes too permissive or too stale, it can either mask regressions or force unnecessary updates for harmless message edits.

## Test/Build Signals
A matching comparison is the direct success signal. Differences in exit code, whitespace, path normalization, line endings, or tool-version wording are the usual failure modes these files help expose.
