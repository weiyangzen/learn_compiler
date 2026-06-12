# Research: sources/cmake/Source/Checks/cm_cxx_unique_ptr.cxx

## Purpose
Supplies the narrow compile probe for baseline `std::unique_ptr` support.

## Important APIs/Data Structures
- The file constructs `std::unique_ptr<int>` with `new int(0)` and returns the dereferenced value.

## Control Flow
- It is compiled by the outer feature script to verify the project’s minimum smart-pointer support independently from `make_unique`.

## Dependencies
- Depends only on `<memory>`.

## Integration Points
- Used by `cm_cxx_features.cmake` through `cm_check_cxx_feature(unique_ptr)`.

## Risks
- This is an API-presence check, not a broader ownership-semantics or ABI test.

## Test/Build Signals
- Signal is compile success inside the configure-time probe.
