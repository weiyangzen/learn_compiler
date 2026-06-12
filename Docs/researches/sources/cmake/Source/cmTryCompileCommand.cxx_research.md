# Research: sources/cmake/Source/cmTryCompileCommand.cxx

## Purpose
Implements the user-facing `try_compile(...)` command entry point, delegating most heavy lifting to `cmCoreTryCompile` while handling top-level validation, target-type selection, configure-log emission, and cleanup.

## Important APIs/Data Structures
The file defines helper `WriteTryCompileEvent` for configure-log recording and the main `cmTryCompileCommand`. It interacts with `cmCoreTryCompile`, `cmTryCompileResult`, `cmConfigureLog`, `cmExecutionStatus`, and `cmStateEnums::TargetType`.

## Control Flow
The command validates minimum arity and rejects `--find-package` role execution. It reads `CMAKE_TRY_COMPILE_TARGET_TYPE`, allowing only `EXECUTABLE` and `STATIC_LIBRARY`, then constructs `cmCoreTryCompile`, parses arguments, and returns early if parsing already handled the situation. On success it runs `TryCompileCode`, optionally logs a `try_compile-v1` event when configure-log version 1 is enabled and `NO_LOG` was not requested, and finally cleans the binary directory for source-file-signature mode unless debug-try-compile is enabled.

## Dependencies
Depends on `cmCoreTryCompile`, configure-log APIs, `cmMakefile`, `cmState`, `cmExecutionStatus`, and the global `cmake` instance.

## Integration Points
This file is the thin boundary between script command dispatch and the core try-compile engine. It also feeds the file-API/configure-log machinery by serializing try-compile results.

## Risks
Most behavior is delegated, so correctness depends heavily on `cmCoreTryCompile`. The top-level function still owns user-facing validation and cleanup policy, and mistakes here could either leak try-compile directories or suppress important configure-log data.

## Test/Build Signals
Tests should cover invalid target-type values, find-package rejection, `NO_LOG`, and cleanup behavior with and without debug try-compile enabled. Build success depends on configure-log support matching the emitted event version name.
