# Research: sources/cmake/Tests/CMakeLib/testCTestBinPacker.cxx

## Purpose
Tests `cmCTestBinPacker` allocation behavior against expected resource layouts, including both round-robin and block packing strategies.

## Important APIs/Data Structures
- `ExpectedPackResult` fixture struct containing slot requests, resource maps, expected success, and expected allocations for two strategies.
- `AllocationComparison` helper near the end of the file.
- `cmCTestBinPackerAllocation`.
- `cmCTestResourceAllocator::Resource`.

## Control Flow
- Declares a static table of packing scenarios with different resource capacities and per-job slot requirements.
- The main test function iterates the scenarios, invokes packing logic, and compares actual allocations against expected round-robin and block layouts.
- Includes both successful packing cases and failure cases where capacity is insufficient.

## Dependencies
- Includes `cmCTestBinPacker.h` and `cmCTestResourceAllocator.h`.
- Uses standard maps, vectors, and strings for fixture setup.

## Integration Points
- Validates scheduling behavior that feeds CTest resource-aware test execution.
- Depends on the same resource representation used by `cmCTestResourceAllocator`, tying packing correctness to allocator state semantics.

## Risks
- Hard-coded allocation expectations can make algorithmic improvements look like regressions unless the intended strategy contract is explicit.
- Resource packing is combinatorial; the fixed cases are useful but cannot prove optimality beyond the scenarios listed.

## Test/Build Signals
- Aggregated under `CMakeLibTests`.
- Presence of both round-robin and block expected outputs signals that strategy selection is part of the tested public behavior.
