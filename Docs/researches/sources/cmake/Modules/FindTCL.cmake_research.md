# Research: sources/cmake/Modules/FindTCL.cmake

## Purpose
This module discovers Tcl and Tk headers, libraries, and helper executables, then exposes aggregate package results for `TCL`, `TK`, and `TCLTK`. It is an older discovery-style module that infers versioned names from whatever partial Tcl/Tk state is already visible.

## Important APIs/Data Structures
- Cache/result variables: `TCL_LIBRARY`, `TK_LIBRARY`, `TCL_INCLUDE_PATH`, `TK_INCLUDE_PATH`, `TCL_TCLSH`, `TK_WISH`, `TCL_FOUND`, `TK_FOUND`, `TCLTK_FOUND`.
- Included helper modules: `FindTclsh.cmake`, `FindWish.cmake`, `CMakeFindFrameworks.cmake`.
- Search lists such as `TCLTK_POSSIBLE_LIB_PATHS` and `TCLTK_POSSIBLE_INCLUDE_PATHS`.
- Multiple `find_package_handle_standard_args` calls, including the mismatch suppression path when included indirectly by `FindTclStub`.

## Control Flow
The module begins by loading framework logic and the `tclsh`/`wish` finders. It then derives candidate version suffixes and path prefixes from any already discovered executable, include, and library locations. Those derived paths feed `find_library` and `find_path` calls for Tcl and Tk, with extra Windows registry hints and macOS framework support. After discovery, it evaluates three package identities separately: `TCL`, `TCLTK`, and `TK`.

## Dependencies
- Internal modules: `FindTclsh.cmake`, `FindWish.cmake`, `CMakeFindFrameworks.cmake`, `FindPackageHandleStandardArgs`.
- Platform-specific facilities: Windows registry queries and macOS frameworks.

## Integration Points
Consumers use `find_package(TCL)` when they need both language runtime artifacts and Tk GUI support. `FindTclStub.cmake` includes this module directly and relies on its variables to locate stub libraries.

## Risks
This module is heuristic-heavy: version strings are guessed from file names, and the search path list is constructed from partially discovered artifacts. Because it resolves three package names in one file, variable leakage and name-mismatch handling are subtle. Modern package-config exports would be more deterministic than this legacy probing logic.

## Test/Build Signals
The build signal is whether `find_package_handle_standard_args` can validate required libraries and headers for `TCL`, `TK`, and `TCLTK`. Debugging usually depends on inspecting the resolved cache variables and whether framework or registry hints produced usable paths.
