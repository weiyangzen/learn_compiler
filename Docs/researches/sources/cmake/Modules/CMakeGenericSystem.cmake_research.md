# Research: sources/cmake/Modules/CMakeGenericSystem.cmake

## Purpose
This module defines the baseline platform defaults used by generic systems: shared/static library naming, link flag conventions, install-prefix initialization, compile-command export toggles, and a handful of global generator behaviors. It is a foundational system-information file rather than a language-specific module.

## Important APIs/data structures
Key variables include library naming flags like `CMAKE_SHARED_LIBRARY_SUFFIX`, `CMAKE_STATIC_LIBRARY_SUFFIX`, `CMAKE_LINK_LIBRARY_FLAG`, include and library path flags, install variables such as `CMAKE_INSTALL_PREFIX`, `CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT`, `CMAKE_INSTALL_DEFAULT_COMPONENT_NAME`, export toggles like `CMAKE_EXPORT_COMPILE_COMMANDS` and `CMAKE_EXPORT_BUILD_DATABASE`, and the helper function `GetDefaultWindowsPrefixBase`.

## Control flow
The file begins by including `CMakeInitializeConfigs`, then seeds generic compile/link naming conventions and several autogen defaults, marks shared-library support globally, and initializes cache options related to RPATH, verbose makefiles, and colored diagnostics. It conditionally enables compile-commands or build-database export for Ninja and Makefile generators, computes a default Windows installation base by reconciling generator architecture and environment variables, and finally initializes `CMAKE_INSTALL_PREFIX` from the environment or a platform default (`/usr/local` on Unix, `Program Files/<project>` on Windows).

## Dependencies
Dependencies include `CMakeInitializeConfigs`, generator state such as `CMAKE_GENERATOR` and `CMAKE_GENERATOR_PLATFORM`, and various environment variables (`ProgramFiles`, `ProgramW6432`, `SystemDrive`, `CMAKE_INSTALL_PREFIX`, `CMAKE_COLOR_DIAGNOSTICS`, `CMAKE_EXPORT_COMPILE_COMMANDS`, `CMAKE_EXPORT_BUILD_DATABASE`). No external executables are called.

## Integration points
Many later system- and language-information files inherit or specialize these defaults. Generators consume the global properties and cache toggles defined here, while install logic uses the initialized prefix and default component name unless projects override them.

## Risks
The Windows install-prefix heuristic is necessarily approximate before full ABI detection, so odd generator/platform combinations can default to a surprising install root. Because this file seeds many baseline cache values early, stale cache entries can also preserve old defaults even after environment or generator changes.

## Test/build signals
Success shows up as sane default library suffixes, initialized install-prefix cache entries, and generator-appropriate toggles like `CMAKE_EXPORT_COMPILE_COMMANDS`. Misbehavior usually appears indirectly through wrong install roots, missing color or compile-database output, or platform files having to override unexpectedly generic defaults.
