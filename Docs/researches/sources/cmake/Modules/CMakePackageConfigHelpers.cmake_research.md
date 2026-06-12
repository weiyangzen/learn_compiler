# Research: sources/cmake/Modules/CMakePackageConfigHelpers.cmake

## Purpose
- Provides package-config generation helpers for install-tree and build-tree exports. The file’s core job is to turn ordinary `*Config.cmake.in` templates into relocatable package config files and version selectors, with special helpers for Apple platform and architecture dispatch.

## Important APIs/Data Structures
- `WRITE_BASIC_PACKAGE_VERSION_FILE(...)` is a compatibility macro that forwards to `write_basic_config_version_file`.
- `CONFIGURE_PACKAGE_CONFIG_FILE(input output ...)` parses `INSTALL_DESTINATION`, optional `INSTALL_PREFIX`, and `PATH_VARS`, then synthesizes `PACKAGE_INIT`, `PACKAGE_PREFIX_DIR`, and `PACKAGE_<var>` substitutions.
- `set_and_check()` and `check_required_components()` are emitted into generated config files unless explicitly disabled.
- `generate_apple_platform_selection_file(...)` and `generate_apple_architecture_selection_file(...)` build selector files by composing branch code and then reusing `configure_package_config_file`.

## Control Flow
- The module includes `WriteBasicConfigVersionFile`, validates arguments, normalizes install prefixes, computes `PACKAGE_RELATIVE_PATH`, and rewrites path variables relative to the final package prefix.
- For `/usr` and `/lib*` installs it injects extra logic to preserve the original prefix when symlink-based “/usr move” layouts would otherwise confuse relocation.
- Apple helpers assemble branch bodies from the supplied include-file arguments, optionally converting unsupported-platform cases into a caller-visible error variable instead of a fatal error.

## Dependencies
- Depends on built-in `cmake_parse_arguments`, `configure_file`, path manipulation commands, and the bundled `WriteBasicConfigVersionFile` module.
- The Apple selectors depend on internal template files under `Internal/ApplePlatformSelection.cmake.in` and `Internal/AppleArchitectureSelection.cmake.in`.

## Integration Points
- Consumed by projects that install `FooConfig.cmake` and `FooConfigVersion.cmake` files.
- The generated files are later executed by downstream `find_package()` calls, so emitted variables and macros become part of a package’s public integration surface.

## Risks
- Absolute `PATH_VARS` only relocate correctly when they stay under `INSTALL_PREFIX`; otherwise generated configs can embed unusable paths.
- Older consumers can mutate `PACKAGE_PREFIX_DIR` indirectly through nested package loads, which the module documentation explicitly warns about.
- Apple architecture selection requires exact list alignment between `SINGLE_ARCHITECTURES` and `SINGLE_ARCHITECTURE_INCLUDE_FILES`.

## Test/Build Signals
- The module is entirely configure-time logic; success is signaled by generated config/version files and by downstream `find_package()` behavior.
- Fatal errors are the main negative signal for bad arguments, missing path variables, unsupported architectures, or invalid install-prefix usage.
