# Research: sources/cmake/Tests/RunCMake/FeatureSummary/FeatureSummaryParentheses-CMP0183-WARN-stderr.txt

## Purpose
This text file is an expected `stderr` fixture for the `FeatureSummary` RunCMake suite. It captures the authoritative output fragment or result status that the matching test case must reproduce.

## Important APIs/Data Structures
There are no code APIs in the file itself. Its interface is the literal text content, line boundaries, and any regex-like conventions the RunCMake harness applies during comparison.

## Control Flow
There is no executable control flow here. The harness runs the matching scenario, captures output or a result code, and compares that actual value against this stored expectation. The current fixture content is: ^CMake Warning \(policy\) at [^ ]*/Modules/FeatureSummary\.cmake:[0-9]+ \(cmake_policy\): Policy CMP0183 is not set: add_feature_info\(\) supports full Condition Syntax\.  Run "cmake --help-policy CMP0183" for policy details\.  Use the c...

## Dependencies
This fixture depends on the matching driver case and harness entry points, especially `sources/cmake/Tests/RunCMake/FeatureSummary/FeatureSummaryParentheses-CMP0183-WARN-stdout.txt`, `sources/cmake/Tests/RunCMake/FeatureSummary/FeatureSummaryParentheses-CMP0183-WARN.cmake`. For `-result.txt` files, the dependency is on process status mapping; for `-stdout` and `-stderr`, it is on exact emitted diagnostics or messages.

## Integration Points
Integration is through filename convention. Sharing the stem `FeatureSummaryParentheses-CMP0183-WARN` with neighboring files lets RunCMake automatically associate this expectation with the correct scenario in `sources/cmake/Tests/RunCMake/FeatureSummary`.

## Risks
Expectation fixtures are brittle by design. Any wording, path, ordering, policy, or formatting change in the producer can break the test even if behavior is otherwise acceptable.

## Test/Build Signals
The build/test signal is direct: pass means the produced `stderr` for `FeatureSummaryParentheses-CMP0183-WARN` matches this file closely enough for the RunCMake harness, and fail means the textual or numeric contract changed.
