# Research: sources/cmake/Source/Checks/Curses/CMakeLists.txt

## Purpose
Defines the miniature standalone CMake project used by the top-level curses probe.

## Important APIs/Data Structures
- It calls `find_package(Curses)`, creates the `CheckCurses` executable, links `CURSES_LIBRARIES`, and conditionally defines one of the `CURSES_HAVE_*` header-shape macros.
- The probe surface is intentionally tiny so failures reflect curses availability rather than broader project configuration.

## Control Flow
- Configuration stops early if `find_package(Curses)` fails.
- On success it exports the discovered include directories to the target, builds `CheckCurses.c`, and adds compile definitions that select the correct include path in the source file.

## Dependencies
- Depends on CMake’s `FindCurses` module and the local `CheckCurses.c` test source.

## Integration Points
- Consumed exclusively by `Source/Checks/Curses.cmake` via `try_compile`.
- Its header-macro definitions mirror what the real project will need when compiling `ccmake`.

## Risks
- Because it is a probe project, it intentionally does not model every real build option; false negatives or positives are possible if the full target links more than this test does.
- Header detection must stay synchronized with the include logic in `CheckCurses.c` and the main curses dialog sources.

## Test/Build Signals
- Signal is straightforward: if this mini-project configures and compiles, the outer curses probe passes.
