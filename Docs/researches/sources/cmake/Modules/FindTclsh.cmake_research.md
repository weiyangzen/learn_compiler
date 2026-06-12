# Research: sources/cmake/Modules/FindTclsh.cmake

## Purpose
This module finds the `tclsh` executable and extracts its runtime version. It primarily supports other Tcl-related find modules that use the interpreter location to infer installation layout.

## Important APIs/Data Structures
- Cache/result variables: `TCL_TCLSH`, `Tclsh_FOUND`, `Tclsh_VERSION`, deprecated `TCLSH_*` names.
- Search list `TCLTK_POSSIBLE_BIN_PATHS`.
- `find_package_handle_standard_args(Tclsh ...)`, with name-mismatch suppression when embedded from `FindTCL` or `FindTclStub`.

## Control Flow
The module derives candidate binary directories and version suffixes from already known Tcl/Tk variables, plus Windows registry hints. It searches for a versioned `tclsh` program name, then pipes `puts $tcl_version` into the located executable using `execute_process` to obtain `Tclsh_VERSION`. Finally it runs FPHSA to declare package success.

## Dependencies
- Existing Tcl/Tk context variables if this module is included transitively.
- Windows registry hints on that platform.
- `FindPackageHandleStandardArgs`.

## Integration Points
`FindTCL.cmake` includes this file early to seed version/path inference for library and header lookup. Projects can also call `find_package(Tclsh)` directly when they only need a Tcl interpreter for code generation or script execution.

## Risks
The module’s search quality depends on surrounding variables that may be unset in direct-use scenarios. Version detection runs the located interpreter, so a broken or cross-target executable can pass `find_program` yet fail operationally.

## Test/Build Signals
The main signals are successful program resolution and a non-error `execute_process` call that returns a usable `Tclsh_VERSION`. FPHSA then converts that state into `Tclsh_FOUND`.
