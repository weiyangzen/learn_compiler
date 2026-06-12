# Research: sources/gcc/gcc/mem-stats.h

## Purpose
Implements GCC's generic memory-accounting framework for container and object allocations, associating byte counts with source locations and allocation-origin categories.

## Important APIs/data structures
- `mem_location`: identifies an allocation site by filename, function, line, origin, and GGC/heap flag.
- `mem_usage`: tracks allocated bytes, allocation count, peak, and instance count, plus dump/sort helpers.
- `mem_usage_pair<T>`: reverse-map payload linking a descriptor to currently accounted bytes.
- Template `mem_alloc_description<T>`: owns maps from source location to usage, from instance pointer to usage, and from object pointer to object-size records.

## Control flow
- Registration APIs create or reuse a usage descriptor for a location and then accumulate size into it.
- Release APIs subtract size and optionally remove reverse-map entries.
- `get_list` filters tracked descriptors by `mem_alloc_origin`, sorts them via `qsort`, and returns a heap array.
- `dump` prints a header, sorted rows, and totals for one origin category.

## Dependencies
- Depends on GCC hash-map infrastructure, pointer hash traits, `inchash`, allocation helpers like `XNEWVEC`/`XCNEWVEC`, and the category definitions from `mem-stats-traits.h`.

## Integration points
- Intended as the reusable backend for memory statistics emitted by GCC container implementations and GGC-aware allocators.
- The `m_ggc` flag lets reports separate garbage-collected and heap-backed usage.

## Risks
- The header is template-heavy and inline, so interface mistakes propagate widely at compile time.
- There is a visible signature inconsistency: the declared `register_descriptor` overload takes `(origin, bool ggc, ...)`, while `register_overhead` calls `register_descriptor(ptr, origin, filename, line, function)` without the `ggc` argument. In this file alone, that looks like an API mismatch that would require another compatible overload or a fix elsewhere.
- Reverse maps are pointer-keyed and assume proper lifetime discipline by callers.

## Test/build signals
- Strong signal is successful compilation of all memory-tracking users plus readable dump output grouped by origin.
- Checking builds and targeted memory-stat regression tests would be needed to validate registration/release symmetry.
