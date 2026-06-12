# Research: sources/cmake/Modules/Internal/CPack/CPackDeb.cmake

## Purpose
This is CPack’s internal Debian package generator. It validates Debian metadata, inspects staged install trees, derives dependencies and debug-symbol payloads, formats control files, and exports the variables needed to build `.deb` artifacts.

## Important APIs/Data Structures
- Key helpers: `cpack_deb_variable_fallback`, `get_component_package_name`, `extract_so_info`, `extract_runpath_and_rpath`, `get_packaging_dirs_of_dependencies`, `cpack_deb_check_description`, `cpack_deb_format_package_description`, `cpack_deb_prepare_package_vars`.
- Core variables: `CPACK_DEBIAN_PACKAGE_*`, `CPACK_DEB_PACKAGE_COMPONENT`, `CPACK_DEB_INSTALL_FILES`, `CPACK_DEB_BINARY_FILES`, `CPACK_DEB_SHARED_OBJECT_FILES`, `CPACK_DEB_UNSTRIPPED_FILES`, `GEN_CPACK_*`.
- External tools: `file`, `readelf`, `objcopy`, `dpkg`, `dpkg-shlibdeps`.

## Control Flow
The file first refuses direct use outside CPack, then defines a large set of helper functions. The main work happens inside `cpack_deb_prepare_package_vars`, which builds a working directory path, scans installed files with the `file` utility, classifies ELF binaries/shared objects/unstripped files, optionally creates debug symbol packages via `readelf` and `objcopy`, and optionally runs `dpkg-shlibdeps` to auto-discover dependencies. It then validates and normalizes Debian metadata such as package name, version, release/epoch, architecture, description, dependencies, and control extras, with component-specific overrides where relevant. Near the end it exports many `GEN_CPACK_*` variables back to the caller for the generator implementation that actually assembles the package.

## Dependencies
- Debian/ELF userland tools: `file`, `readelf`, `objcopy`, `dpkg`, `dpkg-shlibdeps`.
- A pre-staged package tree under `CPACK_TOPLEVEL_DIRECTORY` / `CPACK_TEMPORARY_DIRECTORY`.
- Many CPack variables for component packaging, descriptions, dependencies, compression, control scripts, and debug-symbol generation.

## Integration Points
- Used only by CPack’s Deb generator internals.
- Consumes staged install outputs from the standard CPack pipeline.
- Feeds the generator backend through exported `GEN_CPACK_*` variables, including optional debug-symbol package outputs.

## Risks
- Debian policy validation is strict and fatal for many metadata errors, which is good for correctness but brittle for partially configured packaging setups.
- Dependency/debug-symbol logic assumes ELF tooling and Debian utilities are available and behave in expected formats.
- The file is large and highly stateful; component overrides and auto-generated dependency paths interact in many branches.

## Test/Build Signals
- Success populates the exported `GEN_CPACK_*` variables and, when enabled, `GEN_CPACK_DBGSYM_OUTPUT_FILE_NAME`.
- Failures are explicit, e.g. missing `readelf`/`objcopy`, invalid version syntax, missing maintainer/description, or inability to determine build IDs.
- Useful runtime signals include `CPackDeb Debug:` messages and status output such as dependency generation.
