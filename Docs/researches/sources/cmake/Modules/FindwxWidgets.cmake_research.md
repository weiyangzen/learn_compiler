# Research: sources/cmake/Modules/FindwxWidgets.cmake

## Purpose
This is the modern, feature-rich CMake finder for wxWidgets. It supports both Windows-style installation trees and Unix-style `wx-config` discovery, handles requested components, extracts version information, and can emit an imported target plus helper functions for `.xrc` resource compilation.

## Important APIs/data structures
- Result variables: `wxWidgets_FOUND`, `wxWidgets_VERSION`, `wxWidgets_INCLUDE_DIRS`, `wxWidgets_LIBRARIES`, `wxWidgets_LIBRARY_DIRS`, `wxWidgets_DEFINITIONS`, `wxWidgets_CXX_FLAGS`.
- Imported target: `wxWidgets::wxWidgets`.
- Win32 helper macros: `WX_GET_NAME_COMPONENTS`, `WX_FIND_LIBS`, `WX_CLEAR_LIB`, `WX_CLEAR_ALL_*`, `WX_SET_LIBRARIES`.
- Unix helper macros: `WX_CONFIG_SELECT_GET_DEFAULT`, `WX_CONFIG_SELECT_QUERY_BOOL`, `WX_CONFIG_SELECT_SET_OPTIONS`.
- Resource helpers: `WX_SPLIT_ARGUMENTS_ON`, `WX_GET_DEPENDENCIES_FROM_XML`, `WXWIDGETS_ADD_RESOURCES`.
- Version parser: `wx_extract_version`, which reads `wx/version.h`.

## Control flow
The module first clears its outputs, applies deprecated compatibility handling for `wxWidgets_USE_LIBS`, and decides a discovery style: `win32` for native Windows non-cross builds, otherwise `unix`.

In the Win32 branch, it:
- Expands the requested component set, including common dependency libraries.
- Locates `wxWidgets_ROOT_DIR` and a matching `wxWidgets_LIB_DIR`.
- Infers configuration names like `mswud` or `qtud`.
- Extracts version information from headers.
- Finds release/debug libraries for requested components and system dependencies.
- Builds `wxWidgets_LIBRARIES`, `wxWidgets_INCLUDE_DIRS`, and compile definitions.

In the Unix branch, it:
- Finds `wx-config`.
- Detects selectable dimensions like debug/static/unicode/universal.
- Runs `wx-config --cxxflags` and `--libs`, parsing outputs into include dirs, definitions, compile flags, link flags, and library directories.
- Optionally normalizes MSYS paths and validates that `-lfoo` entries actually resolve on disk.

After either branch, it runs `find_package_handle_standard_args()`, creates `wxWidgets::wxWidgets` if successful, finds `wxrc`, and exposes helper functions that parse XML resource dependencies and create custom build rules.

## Dependencies
- CMake modules: `FindPackageHandleStandardArgs`.
- External tools: `wx-config`, `wxrc`, optionally `cygpath`.
- Platform data: registry keys on Windows, common install paths, environment variables `WX_CONFIG`, `WXRC_CMD`, `wxWidgets_ROOT_DIR`, `WXWIN`.
- CMake primitives heavily used: `find_path`, `find_library`, `find_program`, `execute_process`, `file`, `string`, `list`, `target_*`.

## Integration points
Projects use `find_package(wxWidgets ...)`, then either consume the variables directly or link `wxWidgets::wxWidgets`. `UsewxWidgets.cmake` is exposed through `wxWidgets_USE_FILE` for backward compatibility. The resource helper functions integrate into GUI projects that compile `.xrc` files into generated sources.

## Risks
- The module carries a large amount of legacy behavior, especially in Win32 naming heuristics and compatibility variables.
- Unix discovery trusts `wx-config` output shape and then patches around edge cases such as missing libraries or MSYS path translation.
- Component validation is stronger on Win32 than Unix; the code itself notes a FIXME around `HANDLE_COMPONENTS`.
- The resource helper layer is tightly coupled to `wxrc` output conventions and XML structure.

## Test/build signals
Successful detection yields `wxWidgets_FOUND=TRUE`, valid include/library outputs, and the imported target. Additional signals include parsed version data from `wx/version.h`, successful `wx-config` invocations, and a resolvable `wxWidgets_wxrc_EXECUTABLE` for resource workflows. Failures surface as missing libraries, failed `wx-config` runs, unresolved `-l` entries, or absent setup/header directories.
