# Research: sources/cmake/Source/Modules/FindLibRHash.cmake

## Purpose
Finds LibRHash and exposes it through standard result variables and an imported target.

## Important APIs/Data Structures
- Searches `LibRHash_LIBRARY` and `LibRHash_INCLUDE_DIR`.
- Publishes `LibRHash_FOUND`, `LibRHash_INCLUDE_DIRS`, and `LibRHash_LIBRARIES`.
- Defines imported target `LibRHash::LibRHash`.

## Control Flow
The script finds the library and header, marks both cache entries advanced, calls `find_package_handle_standard_args(...)`, and on success maps the findings into documented variables and an `UNKNOWN IMPORTED` library target.

## Dependencies
- Includes `../../Modules/FindPackageHandleStandardArgs.cmake`.
- Assumes the public header is named `rhash.h`.

## Integration Points
Used by `find_package(LibRHash)` and by CMake’s internal dependency selection when `CMAKE_USE_SYSTEM_LIBRHASH` is enabled.

## Risks
There is no version parsing or ABI validation, so any compatible-looking header/library pair will satisfy the module. Mixed installations could succeed at configure time and fail later at link or runtime.

## Test/Build Signals
The main signal is creation of `LibRHash::LibRHash` with valid include and library paths. A system-package CI leg is the practical regression check.
