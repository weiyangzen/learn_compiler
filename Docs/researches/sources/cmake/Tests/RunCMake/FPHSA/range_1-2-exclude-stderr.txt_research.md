# Research: sources/cmake/Tests/RunCMake/FPHSA/range_1-2-exclude-stderr.txt

## Purpose
This text file is an expected `stderr` fixture for the `FPHSA` RunCMake suite. It captures the authoritative output fragment or result status that the matching test case must reproduce.

## Important APIs/Data Structures
There are no code APIs in the file itself. Its interface is the literal text content, line boundaries, and any regex-like conventions the RunCMake harness applies during comparison.

## Control Flow
There is no executable control flow here. The harness runs the matching scenario, captures output or a result code, and compares that actual value against this stored expectation. The current fixture content is: Could NOT find PseudoRange: Found unsuitable version "2\.0", required range is "1\.0\.\.\.<2\.0" \(found TRUE\)

## Dependencies
This fixture depends on the matching driver case and harness entry points, especially `sources/cmake/Tests/RunCMake/FPHSA/range_1-2-exclude-result.txt`, `sources/cmake/Tests/RunCMake/FPHSA/range_1-2-exclude.cmake`. For `-result.txt` files, the dependency is on process status mapping; for `-stdout` and `-stderr`, it is on exact emitted diagnostics or messages.

## Integration Points
Integration is through filename convention. Sharing the stem `range_1-2-exclude` with neighboring files lets RunCMake automatically associate this expectation with the correct scenario in `sources/cmake/Tests/RunCMake/FPHSA`.

## Risks
Expectation fixtures are brittle by design. Any wording, path, ordering, policy, or formatting change in the producer can break the test even if behavior is otherwise acceptable.

## Test/Build Signals
The build/test signal is direct: pass means the produced `stderr` for `range_1-2-exclude` matches this file closely enough for the RunCMake harness, and fail means the textual or numeric contract changed.
