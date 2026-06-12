# Research: sources/cmake/Modules/GenerateExportHeader.cmake

## Purpose
This module generates a preprocessor header for controlling symbol export/import, deprecation markers, and no-export annotations for libraries. It packages a lot of compiler- and platform-specific visibility knowledge into a reusable CMake API.

## Important APIs/data structures
- Public function: `GENERATE_EXPORT_HEADER(target ...)`.
- Deprecated helper: `add_compiler_export_flags([var])`.
- Internal compiler capability probes: `_test_compiler_hidden_visibility`, `_test_compiler_has_deprecated`.
- Internal generators: `_DO_SET_MACRO_VALUES`, `_DO_GENERATE_EXPORT_HEADER`.
- Generated macros typically include `<BASE>_EXPORT`, `<BASE>_NO_EXPORT`, `<BASE>_DEPRECATED`, `<BASE>_STATIC_DEFINE`, and optionally no-deprecated markers.

## Control flow
On inclusion, the module loads compiler-check helpers. `GENERATE_EXPORT_HEADER()` validates that the target is a library type, probes the compiler for visibility/deprecation support, derives the concrete macro spellings for the platform and target type, parses user overrides such as custom base names or include guards, and writes the final header via `configure_file()` from `exportheader.cmake.in`.

`add_compiler_export_flags()` implements the older workflow: detect support for hidden visibility flags, optionally append `-fvisibility=hidden` and `-fvisibility-inlines-hidden`, and either return them to a caller variable or append them to `CMAKE_CXX_FLAGS`.

## Dependencies
- CMake modules: `CheckCompilerFlag`, `CheckSourceCompiles`, plus compatibility-only includes of `CheckCCompilerFlag` and `CheckCXXCompilerFlag`.
- Target metadata: `TYPE`, `DEFINE_SYMBOL`, and platform/compiler IDs.
- Template file: `exportheader.cmake.in`.

## Integration points
Library targets call `generate_export_header()` during configuration and then include the generated header in public headers or source files. This module sits at the intersection of target properties, compiler visibility defaults, Windows DLL import/export behavior, and public API deprecation policy.

## Risks
- The compiler capability matrix is full of exclusions for old or quirky toolchains, so maintenance burden is high.
- Generated macro names depend on target names and overrides; inconsistent use between targets and headers can break exports subtly.
- `add_compiler_export_flags()` is deprecated, so projects still using it are carrying legacy visibility patterns.

## Test/build signals
The primary signal is successful generation of the export header file with macros matching the target type and compiler capabilities. Secondary signals include positive compiler checks for hidden visibility and deprecated attributes. Misconfiguration usually appears later as missing exports, duplicate symbol visibility, or incorrect DLL import/export behavior during compilation/linking.
