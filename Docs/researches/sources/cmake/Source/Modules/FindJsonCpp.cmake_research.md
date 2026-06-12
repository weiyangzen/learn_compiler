# Research: sources/cmake/Source/Modules/FindJsonCpp.cmake

## Purpose
Locates JsonCpp headers and libraries, extracts version information when possible, and publishes a standard imported target.

## Important APIs/Data Structures
- Searches `JsonCpp_LIBRARY` and `JsonCpp_INCLUDE_DIR`.
- Computes `JsonCpp_VERSION`, `JsonCpp_VERSION_MAJOR`, `JsonCpp_VERSION_MINOR`, and `JsonCpp_VERSION_PATCH` from `json/version.h`.
- Publishes result variables `JsonCpp_FOUND`, `JsonCpp_INCLUDE_DIRS`, and `JsonCpp_LIBRARIES`.
- Defines imported target `JsonCpp::JsonCpp`.

## Control Flow
The module runs `find_library` and `find_path`, then parses the version header with a regex if it exists. It delegates final success handling to `find_package_handle_standard_args(...)`. On success it sets documented result variables and creates `JsonCpp::JsonCpp` with include directories, library location, and `CXX` link language metadata.

## Dependencies
- Includes `../../Modules/FindPackageHandleStandardArgs.cmake`.
- Assumes the standard JsonCpp header layout with `json/json.h` and optionally `json/version.h`.

## Integration Points
Consumed by `find_package(JsonCpp ...)` calls, including CMake’s own dependency selection in `CMakeBuildUtilities.cmake`.

## Risks
Version parsing depends on a specific macro format in `json/version.h`. Header layout variations or distro packaging differences can make version variables empty even when the package is usable.

## Test/Build Signals
Configuration success and creation of `JsonCpp::JsonCpp` are the key build signals. Version-aware call sites should be exercised against both legacy and modern JsonCpp installs.
