# Research: sources/cmake/Modules/InstallRequiredSystemLibraries.cmake

## Purpose
This module discovers compiler-supplied runtime libraries that should be redistributed with installed binaries and optionally emits `install(PROGRAMS)` and `install(DIRECTORY)` rules for them. It primarily covers MSVC, Intel toolchains, and Watcom, and appends findings into `CMAKE_INSTALL_SYSTEM_RUNTIME_LIBS` and `CMAKE_INSTALL_SYSTEM_RUNTIME_DIRECTORIES`.

## Important APIs/Data Structures
- Input knobs: `CMAKE_INSTALL_SYSTEM_RUNTIME_LIBS`, `_SKIP`, `_DESTINATION`, `_COMPONENT`, `_NO_WARNINGS`, `CMAKE_INSTALL_DEBUG_LIBRARIES`, `CMAKE_INSTALL_DEBUG_LIBRARIES_ONLY`, `CMAKE_INSTALL_UCRT_LIBRARIES`, `CMAKE_INSTALL_MFC_LIBRARIES`, `CMAKE_INSTALL_OPENMP_LIBRARIES`.
- Detection state: `_IRSL_HAVE_Intel`, `_IRSL_HAVE_MSVC`, `_Intel_redistdir`, `_Intel_compiler_ver`, `MSVC_REDIST_DIR`, `MSVC_CRT_DIR`, `MSVC_MFC_DIR`, `WINDOWS_KITS_DIR`.
- Output collections: `CMAKE_INSTALL_SYSTEM_RUNTIME_LIBS`, `CMAKE_INSTALL_SYSTEM_RUNTIME_DIRECTORIES`, transient `__install__libs` / `__install_dirs`.
- CMake primitives used heavily: `get_filename_component`, `find_path`, `file(GLOB)`, `cmake_host_system_information`, `install`.

## Control Flow
The file starts by scanning configured C/CXX/Fortran compilers to determine whether Intel or MSVC handling is needed and to locate Intel redistribution roots. The MSVC branch then derives the target architecture, computes the Visual Studio / toolset family, and fills `__install__libs` from version-specific CRT, MFC, OpenMP, and optional UCRT locations, with separate release/debug handling. A later Intel branch appends OS- and language-specific runtime libraries and extra directories, followed by a smaller Watcom branch. At the end, if any runtime libraries were found and the caller did not opt out, the module emits install rules to the default `bin` or `lib` destination.

## Dependencies
- Compiler variables such as `CMAKE_<LANG>_COMPILER_ID`, `CMAKE_<LANG>_COMPILER`, `CMAKE_<LANG>_COMPILER_VERSION`.
- MSVC metadata such as `MSVC_VERSION`, `MSVC_TOOLSET_VERSION`, `MSVC_C_ARCHITECTURE_ID`, `CMAKE_MAKE_PROGRAM`, `CMAKE_VS_WINDOWS_TARGET_PLATFORM_VERSION`.
- Windows registry queries, `cmake_host_system_information`, and environment variables like `SYSTEMROOT`, `ProgramFiles`, `ProgramFiles(x86)`, `CMAKE_WINDOWS_KITS_10_DIR`, `UCRTVersion`, `WindowsSDKVersion`.
- Existing installation commands consume the populated variables later in configure/generate.

## Integration Points
- Designed for `include(InstallRequiredSystemLibraries)` in user projects.
- Feeds packaging/install logic through `CMAKE_INSTALL_SYSTEM_RUNTIME_LIBS` and optional emitted `install(...)` rules.
- Shares runtime selection with downstream installers and CPack generators that package the install tree.
- Intel and MSVC detection depends on earlier compiler discovery modules having populated compiler and toolset variables.

## Risks
- The module hard-codes many historical MSVC/Intel layouts; new toolset releases can fall into the “not yet supported” warning path.
- Missing or partial Visual Studio / Windows SDK installs produce warnings and partial runtime capture instead of guaranteed completeness.
- The logic is Windows-heavy and registry/environment dependent, so cross compilation or custom redistributable layouts can be missed unless the caller pre-seeds variables.
- Because it appends to caller-visible lists, repeated inclusion or caller mutation can change the final runtime set unexpectedly.

## Test/Build Signals
- Success is visible when `CMAKE_INSTALL_SYSTEM_RUNTIME_LIBS` is populated and generated install rules include runtime DLLs/shared libraries.
- Failure signals are warning messages like `system runtime library file does not exist` and explicit unsupported-toolset warnings.
- Build/package validation should inspect the install tree or generated package contents for CRT/MFC/OpenMP/UCRT payloads.
