# Research: sources/cmake/Source/CTest/cmCTestSleepCommand.h

## Purpose
This header declares the free-function implementation of the `ctest_sleep` script command.

## Important APIs/Data Structures
- Declares `bool cmCTestSleepCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`.
- Uses no class wrapper; it follows the CMake pattern for simple stateless commands.

## Control Flow
- The contract is immediate: parse raw arguments, perform the sleep, and report success or script error.

## Dependencies
- Depends only on `cmExecutionStatus` and standard string/vector types at the declaration site.

## Integration Points
- Bound directly into the script-mode command table by `cmCTestScriptHandler`.

## Risks
- The free-function form keeps the API small but leaves no room for retained command state or injected collaborators.

## Test/Build Signals
- Its tiny interface makes it suitable for basic parser/dispatch smoke tests.
