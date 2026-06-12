# Research: sources/cmake/Tests/RunCMake/WorkingDirectory/dirNotExist.cmake

## Purpose
CTest fixture that registers a command with an intentionally missing `WORKING_DIRECTORY` to verify how CTest reports filesystem setup errors.

## Important APIs/Data Structures
Uses `include(CTest)` and `add_test(... WORKING_DIRECTORY ...)`. The critical data item is the nonexistent path `${CMAKE_CURRENT_BINARY_DIR}/thisDirWillNotExist`.

## Control Flow
On configure it declares the test; execution is deferred to CTest, which should later fail before running the touch command because the working directory does not exist.

## Dependencies
Depends on CTest and the `dirNotExist` case in `RunCMakeTest.cmake`.

## Integration Points
Its runtime behavior is captured by `dirNotExist-result.txt`, `dirNotExist-stderr.txt`, and `dirNotExist-stdout.txt`.

## Risks
The exact user-facing error text may vary by CTest version or platform, making the fixtures sensitive to wording changes.

## Test/Build Signals
A passing regression test expects a failure outcome with diagnostics about the missing working directory, not a successful touch command.
