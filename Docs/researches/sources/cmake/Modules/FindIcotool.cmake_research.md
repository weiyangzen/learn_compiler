# Research: sources/cmake/Modules/FindIcotool.cmake

## Purpose
`FindIcotool.cmake` locates the `icotool` executable from the `icoutils` suite and extracts its version for configure-time tool checks.

## Important APIs/Data Structures
Public outputs are `Icotool_FOUND`, `Icotool_VERSION`, `ICOTOOL_EXECUTABLE`, and deprecated alias `ICOTOOL_VERSION_STRING`. No imported targets or helper functions are defined.

## Control Flow
The module runs `find_program` for `icotool`, then, if found, executes `icotool --version` and parses the version string with a regex. It validates the result with `find_package_handle_standard_args` and marks the executable cache entry advanced.

## Dependencies
Dependencies are the `icotool` CLI and `FindPackageHandleStandardArgs`.

## Integration Points
Projects use `find_package(Icotool)` when they need to generate `.ico` or cursor assets during the build, typically via `execute_process` or custom commands.

## Risks
Version parsing assumes the GNU-style `icotool (...) X.Y` output format. The module does not verify any functionality beyond binary existence and recognizable version text.

## Test/Build Signals
Useful signals are a non-empty `ICOTOOL_EXECUTABLE`, parseable `Icotool_VERSION`, and FPHSA success. Failure is typically just an absent tool in PATH.
