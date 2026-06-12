# Research: sources/cmake/Modules/FindDevIL.cmake

## Purpose
`FindDevIL.cmake` locates the DevIL image library family, reports the core IL/ILU/optional ILUT artifacts, derives a semantic version from `il.h`, and creates imported targets for the component libraries.

## Important APIs/data structures
- Result variables: `DevIL_FOUND`, `DevIL_VERSION`, `DevIL_ILUT_FOUND`, legacy `IL_FOUND`.
- Cache variables: `IL_INCLUDE_DIR`, `IL_LIBRARIES`, `ILU_LIBRARIES`, `ILUT_LIBRARIES`.
- Imported targets: `DevIL::IL`, `DevIL::ILU`, `DevIL::ILUT`.

## Control flow
The module searches for `il.h` and the three libraries with architecture-aware path suffixes. It then enters a `block(PROPAGATE DevIL_VERSION)` to parse `IL_VERSION` from `il.h`, decomposes the integer into major/minor/patch components, and reassembles a dotted version string. `find_package_handle_standard_args()` requires IL, ILU, and the include dir, while allowing version or version-range checks. On success it marks ILUT presence separately and creates imported targets, linking `DevIL::ILU` transitively to `DevIL::IL` and `DevIL::ILUT` to `DevIL::ILU`.

## Dependencies
- `FindPackageHandleStandardArgs`
- Header parsing via `file(STRINGS)` and integer math

## Integration points
- Downstream projects can link against progressively richer functionality via `DevIL::IL`, `DevIL::ILU`, and `DevIL::ILUT`.
- Because ILUT is optional, consumers can branch on `DevIL_ILUT_FOUND`.

## Risks
- Version extraction assumes the integer-encoded `IL_VERSION` macro format remains stable.
- The module treats IL and ILU as mandatory for `DevIL_FOUND`, so partial installs are considered not found even if some consumers only need IL.
- Search logic is path-based and does not use pkg-config or config-mode metadata.

## Test/build signals
- Success requires headers plus IL and ILU libraries.
- `DevIL_ILUT_FOUND` is a secondary integration signal for OpenGL-oriented consumers.
- Existence of the imported targets is the main build-time verification hook.
