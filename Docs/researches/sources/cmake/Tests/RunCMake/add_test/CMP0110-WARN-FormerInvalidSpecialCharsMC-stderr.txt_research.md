# Research: sources/cmake/Tests/RunCMake/add_test/CMP0110-WARN-FormerInvalidSpecialCharsMC-stderr.txt

## Purpose

This file is an expected `stderr` snapshot for the `CMP0110-WARN-FormerInvalidSpecialCharsMC-stderr.txt` `RunCMake` case. Its purpose is to pin the user-visible diagnostics or return status produced by the paired scenario so regressions in wording, success/failure mode, or emitted commands are caught by text comparison.

## Important APIs and Data Structures

The substantive data structure is the captured line-oriented `stderr` payload itself, for example `CMake Warning \(policy\) in CMakeLists\.txt:`, `Policy CMP0110 is not set: add_test\(\) supports arbitrary characters in test`, `names\.  Run "cmake --help-policy CMP0110" for policy details\.  Use the`, `cmake_policy command to set the policy and suppress this warning\.`. Comparison is positional and textual rather than semantic, so exact wording, whitespace, and ordering are important parts of the file's API contract with the test harness.

## Control Flow

There is no executable control flow inside the file. Instead, the surrounding `RunCMake` harness produces runtime output from the paired scenario and compares it against this snapshot; a mismatch changes the test outcome. The logical flow therefore lives in the neighboring case script, while this file anchors the expected terminal state.

## Dependencies

Its only direct dependency is the paired scenario that emits the captured text; if that scenario or the harness changes wording, ordering, or status semantics, this file must change in lockstep. In this directory it is most closely paired with `CMP0110-WARN-FormerInvalidSpecialChars.cmake`, `CMP0110-WARN-FormerInvalidSpecialCharsMC.cmake`.

## Integration Points

The file integrates into the CMake `add_test` `RunCMake` regression suite rather than standing alone. It integrates through golden-file comparison, serving as the reference artifact for the corresponding case execution. Related listed files in the same directory include `CMP0110-WARN-FormerInvalidSpecialChars.cmake`, `CMP0110-WARN-FormerInvalidSpecialCharsMC.cmake`, which form the immediate local context for this integration.

## Risks

Golden text fixtures are intentionally strict, which makes them good at catching regressions but also fragile with respect to harmless wording, formatting, or path changes. This snapshot is especially narrow because its meaningful payload is only `CMake Warning \(policy\) in CMakeLists\.txt:`, `Policy CMP0110 is not set: add_test\(\) supports arbitrary characters in test`, so even a one-line difference flips the result. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

The signal is the captured text itself, including lines such as `CMake Warning \(policy\) in CMakeLists\.txt:`, `Policy CMP0110 is not set: add_test\(\) supports arbitrary characters in test`, `names\.  Run "cmake --help-policy CMP0110" for policy details\.  Use the`; the harness treats an exact match as success for the paired expectation. Companion verification artifacts in the same directory include `CMP0110-WARN-FormerInvalidSpecialChars.cmake`, `CMP0110-WARN-FormerInvalidSpecialCharsMC.cmake`.
