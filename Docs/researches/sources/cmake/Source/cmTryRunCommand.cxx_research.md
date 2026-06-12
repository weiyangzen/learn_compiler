# Research: sources/cmake/Source/cmTryRunCommand.cxx

## Purpose
Implements the `try_run()` command on top of `cmCoreTryCompile`. It compiles a generated test executable, optionally runs it, captures outputs, and records results in normal variables, cache entries, and the configure log.

## Important APIs/Data Structures
`TryRunCommandImpl` derives from `cmCoreTryCompile` and adds `TryRunCode`, `RunExecutable`, and `DoNotRunExecutable`. `cmTryRunResult` is a local logging payload holding cache behavior, output text, and exit code. The file also exposes the command entry point `cmTryRunCommand(...)`.

## Control Flow
`cmTryRunCommand` validates argument count and rejects `--find-package` mode. `TryRunCode` parses arguments, rejects incompatible output-variable combinations, creates the run working directory when requested, and calls `TryCompileCode`. If compilation succeeds, it either executes the produced binary through `RunExecutable` or, in cross-compiling mode without an emulator, synthesizes cache variables and `TryRunResults.cmake` through `DoNotRunExecutable`. Results are copied back into the requested variables, optionally logged with `WriteTryRunEvent`, and temporary try-compile artifacts are cleaned unless debug retention is enabled.

## Dependencies
Depends heavily on `cmCoreTryCompile`, `cmMakefile`, `cmState`, `cmSystemTools`, `cmList`, and `cmStringAlgorithms`. Logging goes through `cmConfigureLog` when `CMAKE_BOOTSTRAP` is not defined. File output for cross-compiling guidance uses `cmsys::ofstream`.

## Integration Points
This is the runtime half of the CMake-language `try_run()` command. It integrates with cache management, configure logging, cross-compiling workflows via `CMAKE_CROSSCOMPILING` and `CMAKE_CROSSCOMPILING_EMULATOR`, and the generic try-compile infrastructure inherited from `cmCoreTryCompile`.

## Risks
The file has many mutually exclusive argument modes, so regressions tend to show up as incorrect variable population rather than hard failures. The cross-compiling fallback writes advisory cache entries and a helper file; if that path changes, downstream toolchains may silently stop pre-seeding results correctly. Output-capture behavior also diverges depending on combined vs split stdout/stderr requests.

## Test/Build Signals
Build behavior changes under `CMAKE_BOOTSTRAP`. Error handling uses `cmSystemTools::Error` plus fatal `IssueMessage` at the command boundary. The file contains explicit cleanup and logging hooks, which are good functional signals, but there are no direct tests visible in this source alone.
