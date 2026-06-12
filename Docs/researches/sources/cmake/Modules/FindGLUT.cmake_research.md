# Research: sources/cmake/Modules/FindGLUT.cmake

## Purpose
`FindGLUT.cmake` locates the GLUT or freeglut development package across Windows, macOS, and Unix-like systems, then publishes a normalized `GLUT::GLUT` imported target plus compatibility variables.

## Important APIs/Data Structures
Public outputs are `GLUT_FOUND`, `GLUT_INCLUDE_DIRS`, `GLUT_LIBRARIES`, cache variables such as `GLUT_INCLUDE_DIR` and `GLUT_glut_LIBRARY*`, and imported targets `GLUT::GLUT` plus optional helper targets `GLUT::Xi`, `GLUT::Xmu`, and `GLUT::Cocoa`. `SelectLibraryConfigurations.cmake` is used to combine debug and release variants on Windows.

## Control Flow
The module first optionally probes pkg-config for `glut` or `freeglut`. It then branches by platform: Windows searches include and release/debug libraries; Apple searches the framework and Cocoa dependency; Unix searches X11 helper libs, headers, and `libglut`, with a BeOS special case. After `find_package_handle_standard_args` validates the core include/library pair, the module builds `GLUT_LIBRARIES`, appends optional dependency libraries, and constructs imported targets with configuration-aware locations and interface link requirements.

## Dependencies
Dependencies include `PkgConfig` when available, `FindPackageHandleStandardArgs`, and `SelectLibraryConfigurations.cmake`. On Unix, it relies on X11-side libraries `Xi` and `Xmu`; on macOS, it links Cocoa.

## Integration Points
The module is consumed by `find_package(GLUT)` and intended for `target_link_libraries(... GLUT::GLUT)`. Downstream code also benefits from helper targets representing secondary platform dependencies rather than manual `-lXi`, `-lXmu`, or `Cocoa` wiring.

## Risks
Pkg-config hints do not distinguish debug and release artifacts, so Windows debug inference is approximate. The non-Windows Unix path assumes `Xi` and `Xmu` are relevant whenever found, which may overlink on some environments. The module also relies on historic install layouts and path heuristics rather than modern package configs.

## Test/Build Signals
Healthy runs yield `GLUT_FOUND`, populated include/library variables, and a concrete `GLUT::GLUT` imported target. Useful build signals include debug/release path selection on Windows and presence of interface link dependencies for `Xmu`, `Xi`, or `Cocoa`. Failure usually comes from missing `GL/glut.h` or the core GLUT library.
