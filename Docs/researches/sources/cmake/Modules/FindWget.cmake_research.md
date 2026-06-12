# Research: sources/cmake/Modules/FindWget.cmake

## Purpose
This module finds the `wget` executable for projects that still shell out to an external downloader during configure or build steps.

## Important APIs/Data Structures
- Cache variable `WGET_EXECUTABLE`.
- Result variable `Wget_FOUND`.
- Deprecated compatibility variable `WGET`.
- Dependencies on `FindCygwin.cmake` and `FindMsys.cmake`.

## Control Flow
The module imports Cygwin/MSYS installation roots, runs one `find_program` search for `wget`, finalizes status with `find_package_handle_standard_args(Wget ...)`, marks the cache entry advanced, and mirrors the result into deprecated variable names.

## Dependencies
- `FindCygwin.cmake`.
- `FindMsys.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
Projects can call `find_package(Wget)` and use `WGET_EXECUTABLE` in `execute_process` or custom commands. The documentation explicitly points users toward `file(DOWNLOAD)` as the modern alternative.

## Risks
The module only validates path existence, not network behavior, TLS capabilities, or command-line compatibility. It also preserves legacy naming that can keep old codepaths alive longer than necessary.

## Test/Build Signals
The build signal is simply successful `find_program` resolution and FPHSA success. There are no execution probes.
