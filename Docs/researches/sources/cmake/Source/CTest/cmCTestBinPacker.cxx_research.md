# Research: sources/cmake/Source/CTest/cmCTestBinPacker.cxx

## Purpose
Implements resource-allocation bin packing for CTest's resource scheduling. It answers whether a set of process slot requirements can fit available resources and, if so, assigns each allocation to a concrete resource identifier.

## Important APIs/Data Structures
- `cmCTestBinPackerAllocation::operator==` / `operator!=` support result comparisons in tests and callers.
- Two templated `AllocateCTestResources` overloads implement the recursive search and preparation logic.
- Strategy classes `RoundRobinAllocationStrategy` and `BlockAllocationStrategy` define initial sorting and how the resource order mutates after each tentative allocation.
- Public APIs `cmAllocateCTestResourcesRoundRobin()` and `cmAllocateCTestResourcesBlock()` expose the two heuristics.

## Control Flow
The outer template sorts requested allocations descending by `SlotsNeeded` and sorts resources according to the chosen strategy. The recursive template then walks candidate resources for the current allocation, tentatively assigns one if enough free slots exist, copies and updates the resource map, re-sorts incrementally, and recurses to the next allocation. If a branch fails, it backtracks, clears the tentative assignment, and skips forward past resources with identical free-slot counts to avoid redundant work.

Round-robin keeps heavily used resources moving down according to remaining free slots, while block allocation rotates the just-used resource to the front so subsequent allocations cluster there.

## Dependencies
- `cmCTestResourceAllocator::Resource`, especially its `Free()` and `Locked` fields.
- STL algorithms and vectors/maps only; no external process or filesystem work.

## Integration Points
- Called from higher-level resource scheduling code in CTest when tests request named resource groups with slot counts.
- Returns assignments in-place by writing resource IDs back into each `cmCTestBinPackerAllocation`.

## Risks
- The recursive search copies the full resource map and sorted vector at each depth, so worst-case performance can degrade for larger resource/allocation sets.
- The algorithm is deterministic only relative to the stable sort order and input map ordering, which matters for tests.
- The two heuristics change packing shape but not feasibility; callers must choose based on scheduling goals rather than correctness.

## Test/Build Signals
Best signals are unit tests covering exact assignment outputs, infeasible allocations, equal-capacity resources, and both strategies. Operator equality aids golden-result assertions. Build risk is low because the implementation is self-contained.
