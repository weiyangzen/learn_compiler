# Research: sources/cmake/Source/Modules/FindLibUV.cmake

## Purpose
Finds libuv, derives version metadata from headers, and exposes an imported `LibUV::LibUV` target.

## Important APIs/Data Structures
- Searches `LibUV_LIBRARY` and `LibUV_INCLUDE_DIR`.
- Parses `UV_VERSION_MAJOR`, `UV_VERSION_MINOR`, and `UV_VERSION_PATCH`.
- Publishes `LibUV_FOUND`, `LibUV_VERSION*`, `LibUV_INCLUDE_DIRS`, and `LibUV_LIBRARIES`.
- Defines imported target `LibUV::LibUV`.

## Control Flow
The module first locates the library and include directory. It then probes several possible header locations (`uv-version.h`, `uv/version.h`, `uv.h`) and extracts version components with regex matching. `find_package_handle_standard_args(...)` handles success/failure, after which the module sets result variables and creates the imported target.

## Dependencies
- Includes `../../Modules/FindPackageHandleStandardArgs.cmake`.
- Assumes libuv headers expose `UV_VERSION_*` macros in one of several known files.

## Integration Points
Used by system-libuv builds in `CMakeBuildUtilities.cmake` and by external consumers calling `find_package(LibUV)`.

## Risks
Header probing is format- and layout-dependent, so uncommon packaging can yield an empty version string. Discovery does not validate optional platform link requirements beyond the core library path.

## Test/Build Signals
Good signals are successful target creation plus version-constrained finds on both Windows and non-Windows installs, because CMake’s own build requests different minimum versions by platform.
