# Research: sources/cmake/Source/cmCommands.h

## Purpose
Declares the top-level command-registration functions that populate a `cmState` with compiled-in CMake commands for different execution modes.

## Important APIs/Data Structures
- `void GetScriptingCommands(cmState* state);`
- `void GetProjectCommands(cmState* state);`
- `void GetProjectCommandsInScriptMode(cmState* state);`
- Forward declaration of `cmState`.

## Control Flow
- The header encodes a three-phase registration split:
  - scripting commands valid for script execution,
  - project commands valid for configure/generate,
  - project commands that should instead register as unexpected in script mode.
- Ownership notes in the comment indicate command objects/functions are created by registration and cleaned up by the caller/state machinery.

## Dependencies
- Minimal dependency surface: only a forward declaration of `cmState`.

## Integration Points
- Included by startup or mode-initialization code that decides how to populate the command table.
- Serves as the public entry point for command registration without exposing the large set of concrete command headers.

## Risks
- The interface is small, so most risk is semantic: callers must invoke the right registration combination for the current mode.
- The comment about deletion/ownership reflects historical command registration expectations and needs to stay aligned with `cmState` implementation details.

## Test/Build Signals
- Build signal is mainly header stability.
- Integration tests should ensure each registration function results in the expected command availability map for its mode.
