# Research: sources/cmake/Tests/RunCMake/CompileFeatures/CMP0128WarnMatch-stderr.txt

## Purpose
This file is a golden-output fixture for the `CMP0128WarnMatch` case in `CompileFeatures`. It records the expected process status, stdout, or stderr shape that the harness compares against after running the paired command.

## Important APIs/Data Structures
The primary data structure is the raw text payload itself, with about 23 lines and 20 non-empty lines. Representative content starts with `^CMake Warning \(deprecated\) at CMP0128WarnMatch-(C|CXX)\.cmake:[0-9]+ \(cmake_policy\):; The OLD behavior for policy CMP0128 will be removed from a future version; of CMake\.`. Filename suffixes such as `-stdout`, `-stderr`, and `-result` are significant APIs in the RunCMake harness because they determine how the comparison is applied.

## Control Flow
The file has no executable control flow of its own. The surrounding flow is: the harness runs the `CMP0128WarnMatch` case, captures process outputs, and compares the captured stream associated with `expected_stderr` against this file. As a result, any line-order or whitespace change may alter the test outcome.

## Dependencies
It depends on the companion case files `sources/cmake/Tests/RunCMake/CompileFeatures/CMP0128WarnMatch.cmake`, `sources/cmake/Tests/RunCMake/CompileFeatures/RunCMakeTest.cmake`. The content is also implicitly coupled to platform, generator, locale, or external-tool wording whenever those factors influence emitted diagnostics.

## Integration Points
This file participates in the `CompileFeatures` RunCMake suite, probing language-standard negotiation, feature validation, policy CMP0128 behavior, and feature-cycle diagnostics. Companion fixtures in the same directory include `sources/cmake/Tests/RunCMake/CompileFeatures/CMP0128WarnMatch.cmake`, `sources/cmake/Tests/RunCMake/CompileFeatures/RunCMakeTest.cmake`. Golden text files are the comparison boundary between the harness and user-visible behavior, so they preserve the external contract instead of internal implementation details.

## Risks
Text fixtures are prone to churn when diagnostics, path formatting, or platform-specific wording changes, even if the underlying feature still works correctly. If a fixture becomes too permissive or too stale, it can either mask regressions or force unnecessary updates for harmless message edits.

## Test/Build Signals
A matching comparison is the direct success signal. Differences in exit code, whitespace, path normalization, line endings, or tool-version wording are the usual failure modes these files help expose.
