# Research: sources/cmake/Modules/FindosgText.cmake

## Purpose
This module locates the OpenSceneGraph `osgText` NodeKit through the standard shared OSG helper functions.

## Important APIs/Data Structures
- Result variables: `osgText_FOUND`, `OSGTEXT_LIBRARY`, `OSGTEXT_LIBRARIES`, `OSGTEXT_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgText/Text`.

## Control Flow
The module includes `Findosg_functions.cmake`, probes the include path containing `osgText/Text`, resolves the `osgText` library with release/debug normalization in the helper, and validates both through `find_package_handle_standard_args(osgText ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
It serves as a component-level backend for `FindOpenSceneGraph` and can also be used directly by projects managing OSG variables themselves.

## Risks
The module is intentionally thin and offers no imported targets or explicit handling for non-OSG text stack dependencies such as fonts or FreeType that downstream OSG usage may indirectly require.

## Test/Build Signals
The build signal is successful header and library resolution for `osgText`, followed by FPHSA success.
