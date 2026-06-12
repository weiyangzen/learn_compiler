# Research: sources/gcc/gcc/alloc-pool.cc

## Purpose
`alloc-pool.cc` provides the translation-unit definitions for global state associated with GCC's pool allocator framework and implements reporting of pool-memory statistics.

## Important APIs/Data Structures
- Global variables:
  - `ALLOC_POOL_ID_TYPE last_id`
  - `mem_alloc_description<pool_usage> pool_allocator_usage`
  - `bool after_memory_report`
- Function:
  - `dump_alloc_pool_statistics()`

## Control Flow
- `dump_alloc_pool_statistics()` is intentionally tiny:
  - returns immediately if `GATHER_STATISTICS` is disabled,
  - otherwise delegates reporting to `pool_allocator_usage.dump(ALLOC_POOL_ORIGIN)`.
- The file primarily exists to own storage for globals declared in `alloc-pool.h`.

## Dependencies
- Includes `alloc-pool.h` plus GCC core configuration headers.
- Depends on the `mem_alloc_description<pool_usage>` implementation provided through allocator/memory support headers transitively included by the header.

## Integration Points
- `last_id` is consumed by `base_pool_allocator::initialize()` to assign unique pool identifiers.
- `pool_allocator_usage` is updated by allocation/removal paths in the template implementation from `alloc-pool.h`.
- `after_memory_report` gates whether subsequent pool releases should continue mutating statistics.

## Risks
- Global state means statistics behavior is process-wide rather than per-pool or per-pass.
- If `after_memory_report` is toggled incorrectly elsewhere, leak/overhead reporting can become inconsistent.
- Because most logic is inline in the header, this file must remain synchronized with the header's expectations about global variable names and semantics.

## Test/Build Signals
- No local tests or assertions.
- Behavior is feature-gated by `GATHER_STATISTICS`, so many builds may compile this code but skip it at runtime.
- Reporting goes to GCC's allocator diagnostics infrastructure rather than standalone test hooks.
