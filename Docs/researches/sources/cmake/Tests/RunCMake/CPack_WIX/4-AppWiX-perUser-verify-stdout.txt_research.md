# Research: sources/cmake/Tests/RunCMake/CPack_WIX/4-AppWiX-perUser-verify-stdout.txt

File profile: text fixture; 40 lines / 3098 characters.
Suite context: `CPack_WIX`. RunCMake coverage for WiX installer generation, per-user mode, and version-specific output.

## Purpose
This text fixture captures expected stderr/stdout, menu text, licenses, example payload content, or other inert data consumed by the surrounding RunCMake scenario.

## Important APIs/Data Structures
Important data is encoded directly in the fixture text, including tokens such as `MyLib-1`, `win64`, `windows-arm64`, `Component:`, `INSTALL_ROOT_RemoveFolderComponent`, `INSTALL_ROOT`, `CM_DP_applications`, `bin_RemoveFolderComponent`.

## Control Flow
The file is consumed sequentially by the surrounding verifier, which interprets each line as expected output, menu text, license text, or package metadata.

## Dependencies
This fixture depends on the enclosing `CPack_WIX` scenario to load it at the correct step; by itself it has no executable dependency graph.

## Integration Points
The file is consumed indirectly through `CPack_WIX` verification logic, usually by comparison against generated stdout/stderr or package metadata. Its path `sources/cmake/Tests/RunCMake/CPack_WIX/4-AppWiX-perUser-verify-stdout.txt` is part of the test contract.

## Risks
stdout fixtures can drift if command ordering or formatting changes, even when semantics stay correct.

## Test/Build Signals
The signal is exact or regex-based output matching against this fixture.
