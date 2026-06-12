# Research: sources/cmake/Source/CTest/cmCTestStartCommand.h

## Purpose
This header declares the `ctest_start` dashboard-script command.

## Important APIs/Data Structures
- `cmCTestStartCommand` inherits `cmCTestCommand`.
- Public override: `InitialPass`.
- Private helper: `InitialCheckout(std::ostream&, std::string const&, cmExecutionStatus&) const`.

## Control Flow
- The class follows the normal CMake command lifecycle: parse script arguments in `InitialPass`, then optionally delegate checkout bootstrap to `InitialCheckout`.

## Dependencies
- Depends on `cmCTestCommand`, `cmExecutionStatus`, and output streams.
- The helper uses generic VC logic rather than any repository-specific subclass.

## Integration Points
- Registered by `cmCTestScriptHandler` as `ctest_start`.
- Serves as the initialization gate for dashboard variables and tag creation before `ctest_update`, `ctest_build`, `ctest_test`, and `ctest_submit`.

## Risks
- The header reveals that checkout and startup are tightly coupled inside one command, so future changes to startup sequencing likely touch this interface.

## Test/Build Signals
- The explicit helper function indicates a separate test seam for checkout bootstrapping behavior.
