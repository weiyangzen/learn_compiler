# Research: sources/cmake/Tests/RunCMake/CommandLine/EnvInstallPrefixOverrideWithCmdLineOpt-stdout.txt

## Purpose
This file is a golden-output fixture for the `EnvInstallPrefixOverrideWithCmdLineOpt` case in `CommandLine`. It records the expected process status, stdout, or stderr shape that the harness compares against after running the paired command.

## Important APIs/Data Structures
The primary data structure is the raw text payload itself, with about 4 lines and 3 non-empty lines. Representative content starts with `-- ENV{CMAKE_INSTALL_PREFIX}='[^']*/Tests/RunCMake/CommandLine/install_prefix_set_via_env_var'; -- CMAKE_INSTALL_PREFIX='[^']*/Tests/RunCMake/CommandLine/install_prefix_set_cmd_lin`. Filename suffixes such as `-stdout`, `-stderr`, and `-result` are significant APIs in the RunCMake harness because they determine how the comparison is applied.

## Control Flow
The file has no executable control flow of its own. The surrounding flow is: the harness runs the `EnvInstallPrefixOverrideWithCmdLineOpt` case, captures process outputs, and compares the captured stream associated with `expected_stdout` against this file. As a result, any line-order or whitespace change may alter the test outcome.

## Dependencies
It depends on the companion case files `sources/cmake/Tests/RunCMake/CommandLine/EnvInstallPrefixOverrideWithCmdLineOpt.cmake`, `sources/cmake/Tests/RunCMake/CommandLine/RunCMakeTest.cmake`. The content is also implicitly coupled to platform, generator, locale, or external-tool wording whenever those factors influence emitted diagnostics.

## Integration Points
This file participates in the `CommandLine` RunCMake suite, covering core `cmake` command-line parsing, `--build`/`--install` frontends, tracing, environment handling, version JSON, and `-E` helper subcommands. Companion fixtures in the same directory include `sources/cmake/Tests/RunCMake/CommandLine/EnvInstallPrefixOverrideWithCmdLineOpt.cmake`, `sources/cmake/Tests/RunCMake/CommandLine/RunCMakeTest.cmake`. Golden text files are the comparison boundary between the harness and user-visible behavior, so they preserve the external contract instead of internal implementation details.

## Risks
Text fixtures are prone to churn when diagnostics, path formatting, or platform-specific wording changes, even if the underlying feature still works correctly. If a fixture becomes too permissive or too stale, it can either mask regressions or force unnecessary updates for harmless message edits.

## Test/Build Signals
A matching comparison is the direct success signal. Differences in exit code, whitespace, path normalization, line endings, or tool-version wording are the usual failure modes these files help expose.
