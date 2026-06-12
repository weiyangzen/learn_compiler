# Research: sources/cmake/Modules/FindDoxygen.cmake

## Purpose
`FindDoxygen.cmake` locates Doxygen and optional helper tools (`dot`, `mscgen`, `dia`), provides imported executable targets for them, and implements `doxygen_add_docs()` to generate Doxygen configuration and documentation targets during the build.

## Important APIs/data structures
- Result variables: `Doxygen_FOUND`, `Doxygen_VERSION`, component flags like `Doxygen_dot_FOUND`.
- Backward-compatibility variables: `DOXYGEN_FOUND`, `DOXYGEN_EXECUTABLE`, `DOXYGEN_DOT_EXECUTABLE`, `DOXYGEN_VERSION`.
- Imported targets: `Doxygen::doxygen`, `Doxygen::dot`, `Doxygen::mscgen`, `Doxygen::dia`.
- Helper APIs: `_Doxygen_get_version()`, `_Doxygen_version_validator()`, `_Doxygen_find_doxygen()`, `_Doxygen_find_dot()`, `_Doxygen_find_dia()`, `_Doxygen_find_mscgen()`, `doxygen_quote_value()`, `doxygen_list_to_quoted_strings()`, `doxygen_add_docs()`.
- Generated files: `CMakeDoxyfile.in`, `CMakeDoxygenDefaults.cmake`, project-specific `Doxyfile.<target>`.

## Control flow
The module begins with backward-compatibility handling and Apple app-bundle workarounds, then defines helpers to discover each executable and validate requested Doxygen version ranges. It ensures `doxygen` is always part of the component set, discovers requested components, and runs `find_package_handle_standard_args(... HANDLE_COMPONENTS HANDLE_VERSION_RANGE)`. If Doxygen is found, it generates a template Doxyfile with `doxygen -s -g`, rewrites it into a CMake-substitutable template plus a defaults script, and exposes configuration helpers for quoting and list conversion.

`doxygen_add_docs()` is the operational center: it parses command arguments, computes defaults from the current `project()` metadata, normalizes output and warning-log paths, merges exclusion patterns, identifies source-file dependencies, converts many `DOXYGEN_*` CMake variables into Doxygen syntax, configures a target-specific Doxyfile, and finally creates either a stamp-driven or always-run custom target invoking `doxygen`.

## Dependencies
- `FindPackageHandleStandardArgs`
- The external tools `doxygen`, `dot`, `mscgen`, `dia`
- Broad use of CMake custom-target, file-generation, and policy features

## Integration points
- Standard `find_package(Doxygen COMPONENTS ...)` entry point with imported executable targets for custom-command use.
- `doxygen_add_docs()` integrates documentation generation into normal CMake builds and IDE project views.
- Uses current project metadata (`PROJECT_NAME`, `PROJECT_VERSION`, `PROJECT_DESCRIPTION`) to seed documentation defaults.

## Risks
- The module maintains a large mirrored mapping of Doxygen config tags, so upstream Doxygen option churn can create drift.
- Generated template logic depends on parsing Doxygen's own `-g` output format.
- Backward-compatibility variables and auto-added components complicate behavior across older projects.
- Stamp-file mode requires every listed input to be a real file at configure time, which can surprise projects using directories or generated inputs.

## Test/build signals
- Successful configure yields `Doxygen::doxygen` and any requested helper targets.
- Doxygen version is obtained by executing the discovered binary, so version parsing is an immediate runtime validation signal.
- `doxygen_add_docs()` success produces a generated Doxyfile, custom target, optional stamp file, and clean-file registration for HTML output.
