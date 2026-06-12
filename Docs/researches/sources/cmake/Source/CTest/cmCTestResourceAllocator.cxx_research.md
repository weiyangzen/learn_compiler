# Research: sources/cmake/Source/CTest/cmCTestResourceAllocator.cxx

## Purpose
This file implements the mutable allocator backing CTest resource-group scheduling. It turns an immutable `cmCTestResourceSpec` into lockable counters and provides allocate/deallocate operations per resource type and id.

## Important APIs/Data Structures
- `Resources` is a nested map: resource type -> resource id -> `Resource { Total, Locked }`.
- `InitializeFromResourceSpec` seeds that map from `spec.LocalSocket.Resources`.
- `AllocateResource` and `DeallocateResource` update `Locked` counts with bounds checks.
- `GetResources` exposes the allocator state to schedulers and diagnostics.

## Control Flow
- Initialization clears all prior state and recreates the nested map from the JSON-derived resource specification.
- Allocation fails if either the resource type or id is unknown, or if the requested slot count would exceed capacity.
- Deallocation fails if the target is missing or if the caller attempts to free more slots than are locked.

## Dependencies
- Depends on `cmCTestResourceSpec` for the immutable source model.
- Uses only standard containers otherwise; there is no concurrency or I/O inside this file.

## Integration Points
- `cmCTestMultiProcessHandler` uses this allocator after a separate bin-packing step assigns concrete resource ids to a test's requested groups.
- `GetResources` is also used for error reporting when a request references a missing type or exceeds available capacity.

## Risks
- This layer trusts callers to maintain higher-level allocation plans; it does not understand process groups or rollback beyond per-call success/failure.
- The nested string-keyed maps make lookups simple but may be inefficient for very large resource inventories, though the expected scale is likely small.

## Test/Build Signals
- Equality-friendly `Resource` values and strict boolean return codes make this straightforward to unit test.
- Initialization from spec plus allocate/deallocate round trips are the key observable behaviors.
