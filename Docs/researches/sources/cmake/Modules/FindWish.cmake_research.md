# Research: sources/cmake/Modules/FindWish.cmake

## Purpose
This module finds the Tk `wish` executable, mainly to support broader Tcl/Tk discovery and projects that need the windowing shell at configure or test time.

## Important APIs/Data Structures
- Cache variable `TK_WISH`.
- Result variable `Wish_FOUND`.
- Search list `TCLTK_POSSIBLE_BIN_PATHS`.
- Filename-derived version suffixes such as `wish86`, `wish8.6`.

## Control Flow
If `UNIX` is set, the module gives `cygwish80` an early lookup. It then derives candidate directories and version hints from surrounding Tcl/Tk variables, adds Windows registry-based roots when applicable, builds a list of candidate executable names, and calls `find_program`. The outcome is reduced to a simple boolean `Wish_FOUND`.

## Dependencies
- Existing Tcl/Tk variables when invoked transitively from `FindTCL`.
- Windows registry queries on that platform.
- Standard `find_program`.

## Integration Points
`FindTCL.cmake` includes this module to anchor Tk path inference. Projects can also use it directly when they need to run `wish` scripts or verify Tk shell availability.

## Risks
The module has no `find_package_handle_standard_args` pass, so diagnostics are minimal. Discovery is strongly heuristic and dependent on the partial state of other Tcl/Tk variables. Direct use without prior Tcl/Tk context may be weaker than the documentation implies.

## Test/Build Signals
The only success signal is whether `TK_WISH` resolves. There is no runtime execution or version validation step.
