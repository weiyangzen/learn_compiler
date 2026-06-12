# Research: sources/cmake/Source/cmExecProgramCommand.cxx

## Purpose
Implements the legacy `exec_program()` command by parsing its ad hoc argument structure, executing a subprocess, optionally capturing output, and storing output/return-value results in makefile definitions.

## Important APIs/Data Structures
- Entry point `cmExecProgramCommand(...)`.
- Internal helper `RunCommand(command, output, retVal, dir, verbose, encoding)`.
- Uses `cmsysProcess`, `cmProcessOutput`, and `cmSystemTools`.
- Parses keywords `ARGS`, `OUTPUT_VARIABLE`, and `RETURN_VALUE`.

## Control Flow
The command hand-parses positional and keyword arguments, constructing a single command string and optional working directory. `RunCommand` then configures a `cmsysProcess`: on Windows it runs the command verbatim and handles quoting quirks; on Unix it shells through `/bin/sh -c` and redirects stderr to stdout. After execution, output is decoded, optionally trimmed and stored in the requested variable, and the exit code is saved if requested.

## Dependencies
Depends on `cmsys/Process.h`, `cmExecutionStatus`, `cmMakefile`, `cmProcessOutput`, `cmSystemTools`, and string helpers.

## Integration Points
This file bridges a legacy CMake language command with the lower-level process-execution subsystem. It also interacts with global process-output settings exposed through `cmSystemTools`.

## Risks
The command builds shell command strings manually, so quoting semantics differ across platforms and are inherently fragile. The parser is also positional and stateful, making malformed argument sequences easy to mishandle. Since the command always returns `true` after running, consumers must inspect output variables or return values for subprocess failures.

## Test/Build Signals
Regression tests should cover Windows quoting fixes, working-directory behavior, output trimming, return-value capture, stderr/stdout merging, and failure-state message formatting.
