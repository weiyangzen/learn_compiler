# Research: sources/cmake/Modules/CMakeFindPackageMode.cmake

## Purpose
This internal module implements `cmake --find-package`, a tool mode that evaluates whether a package exists and optionally extracts compile or link flags without configuring a full project. It bootstraps just enough platform and language state to run `find_package` meaningfully.

## Important APIs/data structures
The key entry surfaces are the mode variables `NAME`, `COMPILER_ID`, `LANGUAGE`, `MODE`, and `SILENT`, plus helper functions `set_compile_flags_var` and `set_link_flags_var`. Result variables include `PACKAGE_FOUND`, `PACKAGE_INCLUDE_DIRS`, `PACKAGE_DEFINITIONS`, `PACKAGE_LIBRARIES`, and `PACKAGE_QUIET`.

## Control flow
The module first validates its required arguments, sets a version floor to avoid platform-file ambiguity, and overrides `ENABLE_LANGUAGE` with a no-op to prevent real language enablement. It then includes `CMakeDetermineSystem`, system initialization, and system information, performs a few heuristic target-ABI guesses on Unix and Debian multiarch systems, fakes language compiler identity by setting `CMAKE_<LANGUAGE>_COMPILER` to `dummy` and `CMAKE_<LANGUAGE>_COMPILER_ID` to the requested id, and includes `CMake<Language>Information`. After calling `find_package(NAME QUIET)`, it either reports existence only or extracts include/definition or library variables from conventional package variable names depending on `MODE`.

## Dependencies
Dependencies include `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, `CMakeSystemSpecificInformation`, the chosen `CMake<Language>Information` module, and external utilities like `file` for a 64-bit heuristic. It also relies on conventional package variable naming such as `<Pkg>_INCLUDE_DIRS`, `<PKG>_DEFINITIONS`, and `<Pkg>_LIBRARIES`.

## Integration points
This file is the engine behind the command-line `--find-package` mode used by tools or scripts that want package flags without a full configure. Its synthesized language state and result variables are consumed by the `cmake` front end rather than ordinary in-project CMake code.

## Risks
The module deliberately fakes compiler state and only understands a small set of conventional package variables, so packages with richer target-based exports or unusual variable names may not translate well into compile or link flags. Its ABI and library-architecture guessing is heuristic, which can skew search paths on cross or unusual Unix environments.

## Test/build signals
Success yields `PACKAGE_FOUND` and, for `COMPILE` or `LINK` mode, populated include/definition or library result variables. Failure is explicit for missing required arguments or invalid mode values, while weaker issues show up as packages reported found but with incomplete flags because their config files only expose modern target-based metadata.
