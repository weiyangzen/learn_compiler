# Research: sources/cmake/Modules/CMakeAddFortranSubdirectory.cmake

## Purpose
This module provides `cmake_add_fortran_subdirectory`, a compatibility layer for embedding a Fortran-only subproject into a larger build. It prefers normal `add_subdirectory` when a working Fortran compiler exists, but has a Windows/MSVC fallback that builds the Fortran project as a MinGW external project and exposes imported targets back to the parent project.

## Important APIs/Data Structures
- `_setup_mingw_config_and_build(source_dir build_dir)`: finds and validates `gfortran`, then configures wrapper scripts for MinGW-based configure/build steps.
- `_add_fortran_library_link_interface(library depend_library)`: writes imported link interface metadata.
- `cmake_add_fortran_subdirectory(subdir ...)`: parses arguments, checks language availability, and chooses direct or external-project integration.
- Uses parsed arguments `PROJECT`, `ARCHIVE_DIR`, `RUNTIME_DIR`, `LIBRARIES`, `LINK_LIBRARIES`, `CMAKE_COMMAND_LINE`, and mandatory `NO_EXTERNAL_INSTALL`.

## Control Flow
- Loads `CheckLanguage` and `ExternalProject`.
- If Fortran is supported normally, execution short-circuits to `add_subdirectory`.
- For MSVC without a usable Fortran compiler, it locates a MinGW `gfortran`, validates architecture by parsing `gfortran -v`, writes helper scripts, and registers an `ExternalProject`.
- Creates imported shared libraries pointing at produced `.lib` and `.dll` outputs, then reconstructs link-interface relationships from `LINK_LIBS` groups.

## Dependencies
- Includes `CheckLanguage` and `ExternalProject`.
- Configures auxiliary scripts from `CMakeAddFortranSubdirectory/config_mingw.cmake.in` and `build_mingw.cmake.in`.

## Integration Points
- Bridges a Fortran subproject into a non-Fortran parent build.
- Uses `BUILD_SHARED_LIBS` and `CMAKE_GNUtoMS` assumptions in the fallback path so MinGW outputs can be consumed by MSVC.

## Risks
- The MinGW fallback only supports shared-library style integration; static-library or custom install expectations are not handled.
- Argument parsing around `LINK_LIBRARIES` is convention-driven and easy to misuse.
- Architecture validation depends on compiler output format matching expected regexes.

## Test/Build Signals
- Hard failures for missing `NO_EXTERNAL_INSTALL`, missing `gfortran`, or architecture mismatch.
- Positive signal is either a normal `add_subdirectory` path or creation of imported targets backed by the external build.
