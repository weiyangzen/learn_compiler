# Research: sources/cmake/Tests/RunCMake/XcFramework/export-common.cmake

## Purpose
Shared export/install package-config scenario for XCFramework-aware libraries. It builds both a plain and generator-expression variant of `mylib`, exports them, installs them, and emits Apple-platform selection config files.

## Important APIs/Data Structures
Uses `include(CMakePackageConfigHelpers)`, `add_library`, `target_include_directories`, `set_property(ARCHIVE_OUTPUT_DIRECTORY)`, `install`, `export(SETUP ...)`, `configure_package_config_file`, and `generate_apple_platform_selection_file`. Important data includes `platform_name`, `platform_arg`, archive output paths, and XCFramework locations.

## Control Flow
The script enables C, adjusts bitcode settings, builds `mylib` and `mylib-genex`, installs and exports both targets, writes per-platform package config files, and finally generates top-level Apple platform selection files that choose the right config for macOS/iOS/iOS-simulator/catalyst.

## Dependencies
Depends on `mylib/mylib.c`, the public header, `mylib-config.cmake.in`, package-config helper APIs, and wrapper-supplied `platform_name`/`platform_arg` variables.

## Integration Points
Included by `export-*.cmake` wrapper files; its outputs are later consumed by the `import-*` scenarios and by `RunCMakeTest.cmake` shelling out to `xcodebuild -create-xcframework`.

## Risks
It combines many moving parts: export-set metadata, generator expressions, install-tree layout, and Apple platform-selection files. Regressions can hide until later import scenarios run.

## Test/Build Signals
A successful run leaves per-platform archives, CMake package config files, export files, and top-level XCFramework-aware selectors under `lib/` in both build and install trees.
