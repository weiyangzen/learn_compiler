# Research: sources/cmake/Modules/FindSDL_image.cmake

## Purpose
`FindSDL_image.cmake` locates the SDL_image 1.x library and maps both modern and legacy variable names onto a simple header/library discovery flow.

## Important APIs/data structures
- Policy `CMP0159` supports reliable version-macro parsing.
- Legacy aliases `SDLIMAGE_INCLUDE_DIR` and `SDLIMAGE_LIBRARY` are upgraded into `SDL_IMAGE_INCLUDE_DIR` and `SDL_IMAGE_LIBRARY`.
- Final consumer variables are `SDL_IMAGE_INCLUDE_DIRS`, `SDL_IMAGE_LIBRARIES`, and `SDL_image_VERSION`.

## Control flow
The module first imports old cache variable names if present, then finds `SDL_image.h` and the `SDL_image` library using SDL-specific environment hints and architecture-aware library suffixes. If the header exists, it parses version macros into `SDL_image_VERSION`. It sets aggregate include/library variables, runs `find_package_handle_standard_args`, and mirrors results back into old compatibility variables.

## Dependencies
- Uses `find_path`, `find_library`, `file(STRINGS)`, and `FindPackageHandleStandardArgs`.
- Consumes `SDLIMAGEDIR` and `SDLDIR` hints.

## Integration points
- Meant for downstream consumers still using variable-based integration.
- Serves as the SDL_image counterpart to `FindSDL.cmake` but does not itself create an imported target in the implementation.

## Risks
- The module’s implementation is more compatibility-oriented than modern-target-oriented, so consumers can easily inherit old variable conventions.
- It does not check whether the located library is compatible with the SDL base package found elsewhere.
- Missing or unusual headers can suppress version reporting even when a library is found.

## Test/build signals
- `find_package_handle_standard_args(SDL_image REQUIRED_VARS SDL_IMAGE_LIBRARIES SDL_IMAGE_INCLUDE_DIRS VERSION_VAR SDL_image_VERSION)` is the main configuration gate.
- Version macro parsing from `SDL_image.h` is the primary validation signal beyond mere file existence.
- No compile or runtime checks are performed.
