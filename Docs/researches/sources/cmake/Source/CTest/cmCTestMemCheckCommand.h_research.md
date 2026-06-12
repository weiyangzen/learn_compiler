# Research: sources/cmake/Source/CTest/cmCTestMemCheckCommand.h

## Purpose
Declares the specialized `ctest_memcheck` command class.

## Important APIs/Data Structures
`MemCheckArguments` extends `TestArguments` with a `DefectCount` output variable name. The class overrides `GetName()`, `InitializeActualHandler(...)`, `ProcessAdditionalValues(...)`, and `InitialPass(...)`.

## Control Flow
The header shows that memcheck command behavior is mostly inherited from the generic test-command and handler-command layers, with only handler construction and extra output-variable publishing customized here.

## Dependencies
Depends on `cmCTestTestCommand.h` and standard string support.

## Integration Points
This command class plugs into the CMake scripting command table and selects `cmCTestMemCheckHandler` as the runtime backend.

## Risks
The specialization surface is intentionally narrow, so any memcheck-specific argument that needs richer validation would require this class to grow beyond simple forwarding.

## Test/Build Signals
Compile-time signals are override compatibility and parser struct layout. Runtime signals come from invoking `ctest_memcheck` with and without `DEFECT_COUNT`.
