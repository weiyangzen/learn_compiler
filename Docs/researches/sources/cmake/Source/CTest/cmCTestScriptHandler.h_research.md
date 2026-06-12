# Research: sources/cmake/Source/CTest/cmCTestScriptHandler.h

## Purpose
This header declares the controller for CTest script-mode execution.

## Important APIs/Data Structures
- Public APIs are `AddConfigurationScript`, `ProcessHandler`, static `RunScript`, `UpdateElapsedTime`, `CreateCMake`, `GetCMake`, and `GetMakefile`.
- Private helpers `ReadInScript`, `ExecuteScript`, and `RunConfigurationScript` separate in-process parsing from subprocess execution.
- Persistent state includes the script list, process-scope flags, owned `cmake`/generator/makefile objects, and an optional `ParentMakefile`.

## Control Flow
- The object is configured with one or more scripts, then `ProcessHandler` dispatches them.
- `RunScript` is a convenience wrapper for ad hoc nested script execution.

## Dependencies
- Forward-declares `cmCTest`, `cmGlobalGenerator`, `cmMakefile`, and `cmake` to keep compile-time coupling lower.
- Uses `unique_ptr` ownership for the temporary interpreter objects.

## Integration Points
- This handler is the main implementation behind `ctest -S` and behind the `ctest_run_script` command.
- `ParentMakefile` lets nested in-process runs preserve recursion depth and script context where needed.

## Risks
- Accessors expose raw pointers to owned objects, so callers must understand the handler owns their lifetime.
- Mixing several scripts in one handler means shared state can persist across scripts unless explicitly reset in implementation.

## Test/Build Signals
- The interface surface makes it easy to drive script-mode functional tests without needing to reach into lower-level CMake internals.
