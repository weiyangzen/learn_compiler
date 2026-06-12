# Research: sources/cmake/Modules/FindUnixCommands.cmake

## Purpose
This deprecated module locates a small bundle of Unix command-line tools (`bash`, `cp`, `gzip`, `mv`, `rm`, `tar`) for environments where those tools may come from Cygwin or MSYS rather than the native host.

## Important APIs/Data Structures
- Cache variables: `BASH`, `CP`, `GZIP`, `MV`, `RM`, `TAR`.
- Result variable: `UnixCommands_FOUND`.
- Dependencies on `FindCygwin.cmake` and `FindMsys.cmake`.

## Control Flow
The module imports Cygwin/MSYS install roots, then performs a fixed series of `find_program` calls for each required command. Each result is marked advanced, and a final `find_package_handle_standard_args(UnixCommands REQUIRED_VARS ...)` requires all commands to exist before success is declared.

## Dependencies
- `FindCygwin.cmake`.
- `FindMsys.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
Legacy projects use these variables to shell out to familiar Unix utilities on Windows-like hosts. Modern code is expected to replace this with `${CMAKE_COMMAND} -E` subcommands, which is why the module is deprecated.

## Risks
The module treats the command set as all-or-nothing and does not model version or capability differences. Because it encodes direct tool paths, it can lock a build to a particular POSIX emulation layer in ways newer CMake helper commands avoid.

## Test/Build Signals
The only build signal is whether every requested executable path resolves. There are no execution probes, so tools may still be unusable at runtime even when `UnixCommands_FOUND` is true.
