# Research: sources/cmake/Source/cmVariableWatchCommand.cxx

## Purpose
Implements the CMake-language `variable_watch()` command by wiring named variables to either log output or a user-specified callback command.

## Important APIs/Data Structures
Defines the exported `cmVariableWatchCommand(...)`, the callback payload `cmVariableWatchCallbackData`, the watch callback `cmVariableWatchCommandVariableAccessed`, and a `FinalAction` generator action that unregisters the watch when the makefile's generation lifetime ends.

## Control Flow
The command validates arguments, rejects watches on `CMAKE_CURRENT_LIST_FILE`, allocates callback state, and registers it with the global `cmVariableWatch`. When the watched variable is accessed, the callback prevents recursion with `InCallback`, then either logs the access or synthesizes a `cmListFileFunction` and executes the user command with arguments `(variable, access type, new value, current list file, stack)`. A final generator action removes the watch during teardown.

## Dependencies
Depends on execution and listfile machinery (`cmExecutionStatus`, `cmListFileCache`, `cmMakefile`), diagnostics (`cmMessageType`, `cmSystemTools`), value/property access (`cmValue`), and the global `cmVariableWatch` owned by `cmake`.

## Integration Points
This is the user-facing entry point for programmable variable instrumentation in CMake scripts. It integrates runtime variable access with the listfile command execution engine and generator-action lifetime management.

## Risks
The callback casts away constness on `cmMakefile` to execute commands, which is explicitly acknowledged as ugly and couples watch callbacks to mutable execution state. Recursion prevention is per-watch payload, so complex callback chains can still create indirect feedback loops. The fake line number uses `max()` as a sentinel, which downstream consumers must tolerate.

## Test/Build Signals
Good behavioral signals include registration failure handling, recursion suppression, callback execution, and guaranteed watch cleanup at generator teardown. Build health depends on the command, variable-watch, and generator-action APIs staying aligned.
