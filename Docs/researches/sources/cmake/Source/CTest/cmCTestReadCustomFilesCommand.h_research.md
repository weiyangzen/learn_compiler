# Research: sources/cmake/Source/CTest/cmCTestReadCustomFilesCommand.h

## Purpose
This header declares the script command wrapper for reading custom CTest configuration trees during script execution.

## Important APIs/Data Structures
- `cmCTestReadCustomFilesCommand` inherits `cmCTestCommand`.
- The only declared customization point is `InitialPass(std::vector<std::string> const&, cmExecutionStatus&) const`.

## Control Flow
- The class follows the standard CMake command pattern: once the parser encounters `ctest_read_custom_files`, it invokes `InitialPass` with raw arguments and the current execution status.

## Dependencies
- Pulls in `cmCTestCommand` and forward usage of `cmExecutionStatus`.
- Lifetime and `CTest` access come from the base class.

## Integration Points
- Bound into the script-mode interpreter by `cmCTestScriptHandler`.
- Serves as a bridge from CTest dashboard scripts to the lower-level configuration-tree reader in `cmCTest`.

## Risks
- The interface is intentionally minimal, so validation or richer reporting cannot happen here without changing the command contract.
- Since behavior is all in `InitialPass`, any extension requires touching both the script parser and `cmCTest`.

## Test/Build Signals
- The command surface is narrow and deterministic, making it a low-cost target for script-command smoke tests.
