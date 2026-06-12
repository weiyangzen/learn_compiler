# Research: sources/cmake/Source/CTest/cmCTestResourceAllocator.h

## Purpose
This header declares the in-memory resource allocator used by parallel CTest scheduling to track remaining capacity for named resource instances.

## Important APIs/Data Structures
- Nested `Resource` holds `Total` and `Locked` slot counts and exposes `Free()`.
- `Resource` defines `==` and `!=`, useful for tests that compare allocator state.
- Public methods are `InitializeFromResourceSpec`, `GetResources`, `AllocateResource`, and `DeallocateResource`.
- Internal storage is `std::map<std::string, std::map<std::string, Resource>> Resources`.

## Control Flow
- The interface implies a simple lifecycle: initialize from a parsed spec, inspect current state, then apply allocation and deallocation operations over time.

## Dependencies
- Forward-declares `cmCTestResourceSpec` to avoid pulling JSON/resource parsing details into all allocator consumers.

## Integration Points
- Used primarily by `cmCTestMultiProcessHandler`, which performs higher-level feasibility checks and only asks this class to commit concrete allocations.
- The nested map format matches the resource-spec model: type names map to multiple resource ids.

## Risks
- The API is intentionally low-level and returns only success/failure, so callers must provide their own richer diagnostics.
- No ownership or synchronization policy is encoded here; the allocator assumes a single scheduler mutates it.

## Test/Build Signals
- The declarative API and equality operators suggest this type is designed for direct unit-style verification, especially around capacity accounting.
