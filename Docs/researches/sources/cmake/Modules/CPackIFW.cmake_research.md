# Research: sources/cmake/Modules/CPackIFW.cmake

## Purpose
- Locates Qt Installer Framework tools and provides macros that serialize IFW-specific component, group, repository, and resource settings into CPack configuration.

## Important APIs/Data Structures
- Tool discovery populates `CPACK_IFW_BINARYCREATOR_EXECUTABLE`, `CPACK_IFW_REPOGEN_EXECUTABLE`, `CPACK_IFW_INSTALLERBASE_EXECUTABLE`, `CPACK_IFW_DEVTOOL_EXECUTABLE`, and `CPACK_IFW_ARCHIVEGEN_EXECUTABLE`.
- Version detection manages `CPACK_IFW_FRAMEWORK_VERSION`, `CPACK_IFW_FRAMEWORK_VERSION_SOURCE`, `CPACK_IFW_FRAMEWORK_VERSION_FORCED`, and timeout settings.
- Public macros are `cpack_ifw_configure_component`, `cpack_ifw_configure_component_group`, `cpack_ifw_add_repository`, `cpack_ifw_update_repository`, and `cpack_ifw_add_package_resources`, with helper resolvers for scripts, licenses, and file lists.

## Control Flow
- The module first constructs likely install-path suffixes across many QtIFW versions and uses `find_program` to locate each tool.
- On first inclusion it optionally executes `installerbase` with `--version` or `--framework-version`, falling back to parsing the executable path when needed, then warns if version detection failed.
- Each public macro parses IFW-specific arguments, resolves referenced files to absolute paths, serializes the resulting settings into config fragments using `CPackComponent` helpers, and appends them into `CPACK_OUTPUT_CONFIG_FILE` when `CPack.cmake` is active.

## Dependencies
- Depends on `CPackComponent.cmake`, host-side QtIFW tool installations, `execute_process`, and `CPack.cmake` output-config machinery.

## Integration Points
- Included by projects that use the `IFW` CPack generator and need Qt Installer Framework-specific metadata layered on top of generic component packaging.
- The discovered tool variables are later consumed by the `cpack` IFW generator implementation.

## Risks
- Tool discovery is heuristic and version-list-based, so nonstandard QtIFW install layouts may be missed.
- File resolution helpers downgrade some missing inputs to warnings and unset values, which can defer failures to packaging time.
- As with `CPackComponent`, direct config-file appends depend on inclusion timing and `CPack_CMake_INCLUDED`.

## Test/Build Signals
- Positive signals are discovered tool paths, optionally detected QtIFW version, and serialized IFW settings in the generated CPack config.
- Warnings are emitted for missing scripts/pages and undetected framework version; real packaging failures typically occur later during `cpack -G IFW`.
