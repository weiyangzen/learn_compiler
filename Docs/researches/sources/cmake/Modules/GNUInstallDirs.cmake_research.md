# Research: sources/cmake/Modules/GNUInstallDirs.cmake

## Purpose
This module standardizes install directory variables like `CMAKE_INSTALL_BINDIR` and `CMAKE_INSTALL_LIBDIR` according to GNU/FHS conventions, while also handling special prefixes such as `/`, `/usr`, and `/opt/...`. It is the canonical compatibility layer that lets projects compute relocatable install destinations and their absolute counterparts consistently.

## Important APIs/data structures
- Public variables: `CMAKE_INSTALL_<dir>` and `CMAKE_INSTALL_FULL_<dir>` for standard directory classes.
- Public function: `GNUInstallDirs_get_absolute_install_dir(absvar var [dir])`.
- Internal helpers: `_GNUInstallDirs_cache_path`, `_GNUInstallDirs_cache_path_fallback`, `_GNUInstallDirs_LIBDIR_get_default`, `_GNUInstallDirs_RUNSTATEDIR_get_default`, `_GNUInstallDirs_special_absolute`.
- Policy-sensitive state: `CMP0192` and `CMP0193`.
- Cached prefix memory: `_GNUInstallDirs_LAST_CMAKE_INSTALL_PREFIX`.

## Control flow
The module starts by enabling policy `CMP0140`, reading policy state for newer install-dir behaviors, and defining helper functions to create/update cache entries. It then establishes primitive defaults, defines special-case calculators for `LIBDIR`, `SYSCONFDIR`, `LOCALSTATEDIR`, `RUNSTATEDIR`, and `/`-prefixed cases, and materializes cache variables for all standard directory types.

Derived directories such as `DATADIR`, `LOCALEDIR`, `DOCDIR`, and `RUNSTATEDIR` are handled with fallback semantics so they track changes to parent directories unless explicitly overridden. After caching values and marking them advanced, the module computes `CMAKE_INSTALL_FULL_<dir>` for every standard directory by calling `GNUInstallDirs_get_absolute_install_dir()`.

## Dependencies
- CMake policy machinery and cache APIs.
- Environment/system inspection: distro release files for Debian/Arch/Alpine, conda environment variables, architecture variables like `CMAKE_LIBRARY_ARCHITECTURE` and `CMAKE_SIZEOF_VOID_P`.
- CMake path utilities: `cmake_path`, `file(TO_CMAKE_PATH)`, `return(PROPAGATE)`.

## Integration points
Projects `include(GNUInstallDirs)` and then feed `CMAKE_INSTALL_<dir>` variables into `install()` commands. Packaging logic, install rules, and downstream helper functions depend on the values this module computes. The public `GNUInstallDirs_get_absolute_install_dir()` function also lets projects extend the same logic to custom install variables.

## Risks
- The file is policy-sensitive, so behavior changes across CMake versions can affect cached values and relative-vs-absolute semantics.
- Distro and prefix heuristics are necessarily opinionated; unusual packaging layouts may want overrides.
- Older callers may still depend on the pre-3.20/4.1 behavior where the helper function mutated the input variable.

## Test/build signals
The module’s signals are the populated cache entries and computed `CMAKE_INSTALL_FULL_*` values. Correctness is usually observed through generated install rules and packaging layouts rather than a standalone test. Warnings about missing architecture information or compatibility-mode usage are the main negative signals during configuration.
