# Research: sources/cmake/Modules/FindGnuplot.cmake

## Purpose
`FindGnuplot.cmake` finds the `gnuplot` executable family and, when possible, extracts a version string for use in configure-time feature gating or diagnostics.

## Important APIs/Data Structures
The module exports `Gnuplot_FOUND`, `Gnuplot_VERSION`, `GNUPLOT_EXECUTABLE`, compatibility alias `GNUPLOT`, and deprecated alias `GNUPLOT_VERSION_STRING`. It also consults `CYGWIN_INSTALL_PATH` and `MSYS_INSTALL_PATH`.

## Control Flow
The module includes `FindCygwin.cmake` and `FindMsys.cmake` to gather extra search roots, then runs `find_program` over `gnuplot`, `pgnuplot`, and `wgnupl32`. If found, it executes `--version`, normalizes the version text with regex replacement, stores compatibility variables, and validates through `find_package_handle_standard_args`.

## Dependencies
Dependencies are `FindCygwin.cmake`, `FindMsys.cmake`, `FindPackageHandleStandardArgs`, and the behavior of the `gnuplot --version` CLI.

## Integration Points
Projects integrate through `find_package(Gnuplot)` and then call the executable directly in `execute_process` or custom commands. There are no imported targets because the package is an external tool, not a linkable library.

## Risks
Version parsing only works for newer gnuplot versions that print recognizable output. The search is executable-only, so install layouts with wrapper scripts or nonstandard names can be missed. There is no deeper validation beyond "binary exists and prints something."

## Test/Build Signals
Useful signals are a resolved `GNUPLOT_EXECUTABLE`, a parseable `Gnuplot_VERSION`, and successful `find_package_handle_standard_args` completion. Failures are straightforward: the binary is not in searched locations or does not provide expected version output.
