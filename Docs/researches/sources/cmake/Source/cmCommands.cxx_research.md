# Research: sources/cmake/Source/cmCommands.cxx

## Purpose
Registers compiled-in CMake commands into `cmState`, partitioned into scripting commands, project/configure commands, and the subset that should be rejected in script mode.

## Important APIs/Data Structures
- `GetScriptingCommands(cmState*)`.
- `GetProjectCommands(cmState*)`.
- `GetProjectCommandsInScriptMode(cmState*)`.
- `cmState` registration methods: `AddFlowControlCommand`, `AddBuiltinCommand`, `AddUnexpectedFlowControlCommand`, `AddUnexpectedCommand`, `AddRemovedCommand`, `AddDisallowedCommand`.
- Large include list of individual command implementation entry points.

## Control Flow
- `GetScriptingCommands` populates the command table with flow-control and builtin commands that are valid in script mode, then registers special handlers for unexpected `else`, `endif`, `endforeach`, and similar structure terminators.
- Non-bootstrap builds append more scripting commands and several removed/disallowed legacy command registrations.
- `GetProjectCommands` adds target-, build-, install-, and project-related commands used during normal configure/generate operation. Non-bootstrap builds extend this set further with host/system and extra project commands.
- `GetProjectCommandsInScriptMode` does not register implementations. Instead it marks project-only commands as unexpected when encountered in script mode, with a uniform `"command is not scriptable"` diagnostic.

## Dependencies
- `cmState` is the central dependency because it owns command registration.
- Every included command header contributes a function object or command entry point used during registration.
- `cmPolicies` is needed for `AddDisallowedCommand` on legacy commands such as `exec_program`.

## Integration Points
- Called during CMake startup to build the command table appropriate for the current execution role and bootstrap configuration.
- Provides the connection between command implementation functions and the parser/execution engine in `cmState`.

## Risks
- This file is a manual registry. Adding, removing, or renaming commands requires coordinated edits here or commands will be unavailable.
- Script-mode restrictions are hard-coded, so divergence from actual command capabilities is possible.
- Bootstrap conditionals can easily drift from the supported feature set if new commands forget to guard includes and registrations consistently.

## Test/Build Signals
- High-value tests verify that commands are present in the right mode, absent or rejected in script mode when expected, and that removed/disallowed commands emit the intended policy guidance.
- Build failures here often surface as missing includes or registration symbol mismatches after command refactors.
