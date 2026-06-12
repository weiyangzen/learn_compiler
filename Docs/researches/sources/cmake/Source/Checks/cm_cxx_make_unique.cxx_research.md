# Research: sources/cmake/Source/Checks/cm_cxx_make_unique.cxx

## Purpose
Supplies the narrow compile probe for `std::make_unique` support.

## Important APIs/Data Structures
- The file constructs a `std::unique_ptr<int>` via `std::make_unique<int>(0)` and returns the dereferenced value.

## Control Flow
- Compile success means both the language mode and the standard library expose the `make_unique` facility CMake expects.

## Dependencies
- Depends only on `<memory>`.

## Integration Points
- Used by `cm_cxx_features.cmake` through `cm_check_cxx_feature(make_unique)`.

## Risks
- This is a narrow API-presence test; it does not prove every smart-pointer edge case works.

## Test/Build Signals
- Signal is compile success during configure-time feature probing.
