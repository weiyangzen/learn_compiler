# Research: sources/cmake/Source/Checks/Curses.cmake

## Purpose
Implements the top-level configure-time probe for curses usability. It does not just look for headers or libraries; it compiles a tiny subproject to verify the toolchain can build against the discovered curses installation.

## Important APIs/Data Structures
- Key variables are `CMakeCheckCurses_ARGS`, `CMakeCheckCurses_COMPILED`, and `CMakeCheckCurses_OUTPUT`.
- The script uses `cm_message_checks_compat` for version-portable status messaging and `try_compile` against the dedicated `Source/Checks/Curses` subproject.

## Control Flow
- The script gathers any user-supplied curses cache hints, removes the prior probe build tree, and runs `try_compile` on the subproject.
- It then normalizes the result out of the cache, emits pass/fail messages, and appends the compiler output to either `CMakeOutput.log` or `CMakeError.log`.

## Dependencies
- Depends on `cm_message_checks_compat.cmake` and the `Source/Checks/Curses` probe project.

## Integration Points
- This check gates whether the curses dialog (`ccmake`) can be built in the current environment.
- It integrates user-provided `CURSES_*` cache entries so manual toolchain overrides are honored during probing.

## Risks
- A successful `find_package(Curses)` elsewhere is not sufficient; this probe can still fail on header/library mismatches or unusable compile flags.
- Because it deletes and recreates its probe build directory, debugging requires looking at the logged compiler output.

## Test/Build Signals
- Primary signals are the pass/fail status message and the appended `CMakeOutput.log`/`CMakeError.log` entries containing the probe build output.
