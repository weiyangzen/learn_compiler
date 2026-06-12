# Research: sources/cmake/Tests/RunCMake/CompilerNotFound/BadCompilerCXX-stderr-NMake.txt

## Purpose
This file is a golden-output fixture for the `BadCompilerCXX-stderr-NMake.txt` case in `CompilerNotFound`. It acts as a data fixture consumed by a neighboring command-line or archive test.

## Important APIs/Data Structures
The primary data structure is the raw text payload itself, with about 19 lines and 14 non-empty lines. Representative content starts with `CMake Error at BadCompilerCXX\.cmake:2 \(enable_language\):; The CMAKE_CXX_COMPILER:; no-CXX-compiler`. Filename suffixes such as `-stdout`, `-stderr`, and `-result` are significant APIs in the RunCMake harness because they determine how the comparison is applied.

## Control Flow
The file has no executable control flow of its own. The surrounding flow is driven by a neighboring script that reads or references this text as structured test input. As a result, any line-order or whitespace change may alter the test outcome.

## Dependencies
It depends on the companion case files `sources/cmake/Tests/RunCMake/CompilerNotFound/RunCMakeTest.cmake`. The content is also implicitly coupled to platform, generator, locale, or external-tool wording whenever those factors influence emitted diagnostics.

## Integration Points
This file participates in the `CompilerNotFound` RunCMake suite, ensuring CMake reports clear errors when configured compilers are missing or invalid. Companion fixtures in the same directory include `sources/cmake/Tests/RunCMake/CompilerNotFound/RunCMakeTest.cmake`. Golden text files are the comparison boundary between the harness and user-visible behavior, so they preserve the external contract instead of internal implementation details.

## Risks
Text fixtures are prone to churn when diagnostics, path formatting, or platform-specific wording changes, even if the underlying feature still works correctly. If a fixture becomes too permissive or too stale, it can either mask regressions or force unnecessary updates for harmless message edits.

## Test/Build Signals
A matching comparison is the direct success signal. Differences in exit code, whitespace, path normalization, line endings, or tool-version wording are the usual failure modes these files help expose.
