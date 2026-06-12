# Research: sources/cmake/Source/cmGetFilenameComponentCommand.cxx

## Purpose

This file implements `get_filename_component()`. It extracts or resolves path components, can locate programs and split program arguments, can expand registry-backed paths on Windows, and can optionally cache the computed result.

## Important APIs And Data Structures

- `cmGetFilenameComponentCommand(args, status)`: command entry point.
- Supported components include `DIRECTORY`/`PATH`, `NAME`, `PROGRAM`, `EXT`, `NAME_WE`, `LAST_EXT`, `NAME_WLE`, `ABSOLUTE`, and `REALPATH`.
- Optional modifiers include `PROGRAM_ARGS`, `BASE_DIR`, and trailing `CACHE`.

## Control Flow

The command validates argument count and marks fatal error occurrence on malformed usage. If the final token is `CACHE`, it short-circuits when the destination variable already exists and is not `NOTFOUND`.

It optionally expands Windows registry placeholders, then dispatches by the requested component:

- Basic name/path/extension modes call `cmSystemTools` helpers.
- `PROGRAM` first tries `FindProgram` on the full string, then falls back to splitting program and arguments and separately storing `PROGRAM_ARGS`.
- `ABSOLUTE` and `REALPATH` collapse relative paths against a base directory, optionally resolve symlinks, and normalize path casing.

Results are stored either in the cache or in the normal makefile scope.

## Dependencies

The implementation uses `cmExecutionStatus`, `cmMakefile`, `cmStateTypes`, `cmStringAlgorithms`, `cmSystemTools`, and `cmValue`.

## Integration Points

- Uses platform information from `cmMakefile::PlatformIs64Bit()` for registry view selection.
- Uses cache APIs for persistent results and normal definitions for non-cache results.

## Risks

- Windows registry expansion and program-argument splitting are platform- and quoting-sensitive.
- `REALPATH` behavior depends on filesystem state, symlink resolution, and actual-case normalization.
- The command still sets a fatal error flag for some malformed usages, which can affect broader processing.

## Test/Build Signals

- Strong regression cases include cache short-circuiting, `PROGRAM_ARGS` extraction, registry expansion fallback between 32-bit and 64-bit views, `BASE_DIR` handling, and unknown component rejection.
- `PATH` versus `DIRECTORY` and `EXT` versus `LAST_EXT` are simple but important command-compatibility checks.
