# Research: sources/cmake/Tests/RunCMake/FetchContent_find_package/Redirect_find_package_MODULE-stdout.txt

## Purpose
This text file is an expected `stdout` fixture for the `FetchContent_find_package` RunCMake suite. It captures the authoritative output fragment or result status that the matching test case must reproduce.

## Important APIs/Data Structures
There are no code APIs in the file itself. Its interface is the literal text content, line boundaries, and any regex-like conventions the RunCMake harness applies during comparison.

## Control Flow
There is no executable control flow here. The harness runs the matching scenario, captures output or a result code, and compares that actual value against this stored expectation. The current fixture content is: (-- )?find_package\(FirstProject\): (-- )?Confirmation project has been added (-- )?FirstProject_FOUND = 1 (-- )?FetchContent_MakeAvailable\(FirstProject\): (-- )?FetchContent_MakeAvailable\(SecondProject\): (-- )?Confirmation project ha...

## Dependencies
This fixture depends on the matching driver case and harness entry points, especially `sources/cmake/Tests/RunCMake/FetchContent_find_package/Redirect_find_package_MODULE.cmake`. For `-result.txt` files, the dependency is on process status mapping; for `-stdout` and `-stderr`, it is on exact emitted diagnostics or messages.

## Integration Points
Integration is through filename convention. Sharing the stem `Redirect_find_package_MODULE` with neighboring files lets RunCMake automatically associate this expectation with the correct scenario in `sources/cmake/Tests/RunCMake/FetchContent_find_package`.

## Risks
Expectation fixtures are brittle by design. Any wording, path, ordering, policy, or formatting change in the producer can break the test even if behavior is otherwise acceptable.

## Test/Build Signals
The build/test signal is direct: pass means the produced `stdout` for `Redirect_find_package_MODULE` matches this file closely enough for the RunCMake harness, and fail means the textual or numeric contract changed.
