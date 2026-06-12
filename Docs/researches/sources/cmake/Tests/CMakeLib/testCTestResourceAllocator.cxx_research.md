# Research: sources/cmake/Tests/CMakeLib/testCTestResourceAllocator.cxx

## Purpose
Verifies `cmCTestResourceAllocator` initialization, allocation, deallocation, and free-capacity reporting against a fixed GPU resource specification.

## Important APIs/Data Structures
- Static `cmCTestResourceSpec spec` containing GPU IDs and slot counts.
- `cmCTestResourceAllocator`.
- Section functions `testInitializeFromResourceSpec`, `testAllocateResource`, `testDeallocateResource`, and `testResourceFree`.
- Nested resource maps `std::map<std::string, std::map<std::string, Resource>>`.

## Control Flow
- Initializes an allocator from the static spec and compares the resulting resource table to expected state.
- Runs multiple allocation/deallocation sequences, checking return values and internal resource usage counters after each operation.
- Validates free-resource queries in the final section.
- `testCTestResourceAllocator()` aggregates section results and returns failure if any mismatch occurs.

## Dependencies
- Includes `cmCTestResourceAllocator.h`, `cmCTestResourceSpec.h`, and `cmJSONState.h`.

## Integration Points
- Core validation for the resource bookkeeping layer that underpins resource groups and bin packing in CTest.
- Shares the same resource-spec type read by `testCTestResourceSpec.cxx`, linking parser correctness to allocator correctness.

## Risks
- Focuses on a single resource kind (`gpus`) and one static spec, so broader mixed-resource interactions are outside this file.
- State-heavy tests can be brittle if allocator APIs change how zero-slot or over-allocation cases are represented.

## Test/Build Signals
- Aggregated under `CMakeLibTests`.
- Section names show coverage across the allocator lifecycle, not just happy-path initialization.
