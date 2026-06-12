# Research: sources/cmake/Source/cmMakeDirectoryCommand.cxx

## Purpose
`cmMakeDirectoryCommand.cxx` implements the `make_directory(...)` command. Its job is narrow: validate the call shape, enforce CMake's write-safety policy, and create the requested directory on disk.

## Important APIs/Data Structures
- `cmMakeDirectoryCommand(std::vector<std::string> const& args, cmExecutionStatus& status)`: the full command implementation.
- `cmExecutionStatus::SetError(...)`: used for user-facing failure reporting.
- `cmMakefile::CanIWriteThisFile(...)`: central guard against writing into protected source-tree locations.
- `cmSystemTools::MakeDirectory(...)`: filesystem side effect.
- `cmSystemTools::SetFatalErrorOccurred()`: escalates write-policy violations into fatal configure state.

## Control Flow
The command follows a simple linear path:
1. Require exactly one argument.
2. Ask the current makefile whether the destination path is writable under current source/build policy.
3. If disallowed, emit an error, mark a fatal error, and return failure.
4. Otherwise call `cmSystemTools::MakeDirectory` on the provided path and return success.

There is no path normalization, no multi-directory loop, and no explicit handling of filesystem creation failure in this file; success is assumed after the `cmSystemTools` call.

## Dependencies
- `cmExecutionStatus` for command error propagation.
- `cmMakefile` for policy-aware write checks.
- `cmSystemTools` for the actual directory creation and fatal-error flagging.

## Integration Points
This command is a thin front-end over the broader makefile policy system. It depends on `cmMakefile::CanIWriteThisFile` to honor settings such as disabled source changes and disabled in-source builds, rather than re-implementing those rules locally.

## Risks
- Filesystem failure after `cmSystemTools::MakeDirectory` is not checked here, so downstream error fidelity depends on `cmSystemTools`.
- The command treats the path as a single opaque argument; caller-side list expansion semantics must already be resolved before entry.
- Source-tree write attempts are fatal, which is correct for policy enforcement but can make recovery abrupt during script execution.

## Test/Build Signals
- Good tests are argument-count validation, allowed build-tree creation, and denied source-tree creation when source changes are disabled.
- The explicit fatal-error flag on write-policy violations is a strong behavioral signal and should be covered in command tests.
- No compile-time guards or platform-specific branches appear in this file.
