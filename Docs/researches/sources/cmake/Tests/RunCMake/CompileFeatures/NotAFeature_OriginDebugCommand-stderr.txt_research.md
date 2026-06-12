# Research: sources/cmake/Tests/RunCMake/CompileFeatures/NotAFeature_OriginDebugCommand-stderr.txt

## Purpose
This file is a golden-output fixture for the `NotAFeature_OriginDebugCommand` case in `CompileFeatures`. It records the expected process status, stdout, or stderr shape that the harness compares against after running the paired command.

## Important APIs/Data Structures
The primary data structure is the raw text payload itself, with about 6 lines and 5 non-empty lines. Representative content starts with `CMake Error at NotAFeature_OriginDebugCommand\.cmake:4 \(target_compile_features\):; target_compile_features specified unknown feature "not_a_feature" for; target "somelib"\.`. Filename suffixes such as `-stdout`, `-stderr`, and `-result` are significant APIs in the RunCMake harness because they determine how the comparison is applied.

## Control Flow
The file has no executable control flow of its own. The surrounding flow is: the harness runs the `NotAFeature_OriginDebugCommand` case, captures process outputs, and compares the captured stream associated with `expected_stderr` against this file. As a result, any line-order or whitespace change may alter the test outcome.

## Dependencies
It depends on the companion case files `sources/cmake/Tests/RunCMake/CompileFeatures/NotAFeature_OriginDebugCommand.cmake`, `sources/cmake/Tests/RunCMake/CompileFeatures/RunCMakeTest.cmake`. The content is also implicitly coupled to platform, generator, locale, or external-tool wording whenever those factors influence emitted diagnostics.

## Integration Points
This file participates in the `CompileFeatures` RunCMake suite, probing language-standard negotiation, feature validation, policy CMP0128 behavior, and feature-cycle diagnostics. Companion fixtures in the same directory include `sources/cmake/Tests/RunCMake/CompileFeatures/NotAFeature_OriginDebugCommand.cmake`, `sources/cmake/Tests/RunCMake/CompileFeatures/RunCMakeTest.cmake`. Golden text files are the comparison boundary between the harness and user-visible behavior, so they preserve the external contract instead of internal implementation details.

## Risks
Text fixtures are prone to churn when diagnostics, path formatting, or platform-specific wording changes, even if the underlying feature still works correctly. If a fixture becomes too permissive or too stale, it can either mask regressions or force unnecessary updates for harmless message edits.

## Test/Build Signals
A matching comparison is the direct success signal. Differences in exit code, whitespace, path normalization, line endings, or tool-version wording are the usual failure modes these files help expose.
