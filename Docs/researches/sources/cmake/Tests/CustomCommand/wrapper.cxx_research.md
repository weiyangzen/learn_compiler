# Research: sources/cmake/Tests/CustomCommand/wrapper.cxx

## Purpose
This file belongs to the broad custom-command regression fixture for generated sources, wrapper tools, command quoting, and build-event ordering and acts as an executable-side probe that returns success only when the expected build or runtime condition holds.

## Important APIs/data structures
- Function `main()` is defined here.
- Header dependency `stdio.h` shapes the available ABI or constants.
- Header dependency `string.h` shapes the available ABI or constants.

## Control flow
- `main()` executes a straight-line validation path through `fprintf()`, `fopen()`, `wrapped_help()`, `wrapped()`, `fclose()`, `strcmp()` before returning a pass/fail status.

## Dependencies
- Includes `stdio.h`.
- Includes `string.h`.
- Expects externally provided symbol `wrapped_help()`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/CustomCommand/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, `check_mark.cmake`, `compare_options.cmake`, `empty_command.cxx`, `gen_redirect_in.c`, which together define the fixture behavior.

## Risks
- The file is intentionally tiny, so the main risk is accidental breakage of the surrounding build wiring rather than complex internal state.

## Test/build signals
- Uses process exit codes as the primary pass/fail signal for the enclosing CTest case or build step.
- Emits diagnostics directly to stdout/stderr when a check fails.
