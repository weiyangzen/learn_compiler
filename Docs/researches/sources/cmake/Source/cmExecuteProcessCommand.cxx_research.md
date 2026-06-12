# Research: sources/cmake/Source/cmExecuteProcessCommand.cxx

## Purpose
Implements the `execute_process()` command body. It parses command arguments, configures a `cmUVProcessChain`, manages stdin/stdout/stderr routing, captures results into CMake variables, and enforces timeout and fatal-error policy behavior.

## Important APIs/data structures
- `Arguments` parse struct holds `COMMAND`, variable targets, files, timeout, encoding, environment edits, and fatal-mode settings.
- `cmUVProcessChainBuilder` and `cmUVProcessChain` model the spawned process pipeline.
- `ReadData` buffers output streams until completion.
- `cmExecutionStatus` carries command failure text and exposes the owning `cmMakefile`.

## Control flow
- Rejects empty invocation, unknown arguments, missing `COMMAND`, invalid timeout, invalid `COMMAND_ERROR_IS_FATAL`, and disallowed output paths.
- Normalizes input/output/error file paths relative to `WORKING_DIRECTORY`.
- Builds the command chain, optional working directory, optional environment override/modification, and output stream topology.
- Starts the chain, optionally arms a libuv timer, streams output through `cmProcessOutput`, stores captured variables, then computes result/result-list variables.
- Applies `ANY` or `LAST` fatal handling after execution and marks fatal errors through `cmSystemTools::SetFatalErrorOccurred()`.

## Dependencies
- Parsing and diagnostics: `cmArgumentParser`, `cmDiagnostics`, `cmPolicies`, `cmMessageType`.
- Execution and I/O: `cmUVProcessChain`, `cmUVStream`, `cmProcessOutput`, `uv`.
- Build-language integration: `cmExecutionStatus`, `cmMakefile`, `cmList`, `cmSystemTools`, `cmEnvironment`.

## Integration points
- Writes command outputs and exit information back into makefile definitions.
- Reads policy `CMP0176` to choose default output decoding behavior.
- Reads `CMAKE_EXECUTE_PROCESS_COMMAND_ERROR_IS_FATAL` and `CMAKE_EXECUTE_PROCESS_COMMAND_ECHO` for default behavior.

## Risks
- Output merging changes behavior when output and error variables alias.
- Bootstrap builds reject environment modification entirely.
- Timeout handling terminates the chain but still needs correct partial-output flushing.
- Platform-specific file opening and the Apple append workaround can hide portability bugs.

## Test/build signals
- The file has many explicit fatal and author-diagnostic branches, which are natural regression-test anchors.
- Conditional code for `_WIN32`, Apple, bootstrap builds, and `CMP0176` indicates broad platform/policy coverage requirements.
- Helper functions at the end sanitize CRLF, NULs, and trailing whitespace, signaling text-normalization expectations in tests.
