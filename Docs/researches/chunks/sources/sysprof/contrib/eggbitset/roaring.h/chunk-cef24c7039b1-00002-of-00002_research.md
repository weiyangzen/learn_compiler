## `sources/sysprof/contrib/eggbitset/roaring.h`

This chunk is the public C API declaration surface for Roaring bitmap operations. It exposes construction, copying, set algebra, mutation, range operations, serialization formats, iteration, rank/select queries, statistics, and memory management for `roaring_bitmap_t`.

Purpose: define ABI-facing functions and inline helpers for manipulating compressed 32-bit integer sets. The API is allocation-heavy for non-inplace operations and consistently documents when the caller owns returned memory.

Important symbols:
- `roaring_bitmap_of`, `roaring_bitmap_copy`, `roaring_bitmap_overwrite`, `roaring_bitmap_free`
- Set operations: `and`, `or`, `xor`, `andnot`, plus inplace and cardinality-only variants
- Batch operations: `roaring_bitmap_or_many`, `roaring_bitmap_or_many_heap`, `roaring_bitmap_xor_many`
- Mutation: `add`, `add_checked`, `add_many`, `remove`, `remove_checked`, `remove_many`
- Range helpers: `roaring_bitmap_add_range`, `remove_range`, closed-range variants
- Queries: `contains`, `contains_range`, `get_cardinality`, `range_cardinality`, `is_empty`, `equals`, subset checks
- Compression/memory: `run_optimize`, `remove_run_compression`, `shrink_to_fit`
- Serialization: native, portable, safe portable, size probes, and frozen zero-copy view APIs
- Iteration: callback iteration and `roaring_uint32_iterator_t` stateful iterator API
- Rank/select/min/max/statistics APIs

Dependencies visible in the chunk:
- Internal container access helpers: `ra_get_index`, `ra_get_container_at_index`, `container_contains`
- Internal storage member: `r->high_low_container`
- Types defined elsewhere: `roaring_bitmap_t`, `roaring_iterator`, `roaring_iterator64`, `roaring_statistics_t`
- Standard C integer/bool/size types: `uint32_t`, `uint64_t`, `uint16_t`, `uint8_t`, `int32_t`, `size_t`, `bool`

Integration role: this header is likely consumed by EggBitset/Sysprof code as a vendored Roaring Bitmap interface. Because it includes inline implementations like `roaring_bitmap_contains`, callers compile against internal layout assumptions, so changes to `roaring_bitmap_t` or `high_low_container` affect ABI/API compatibility.

Risks:
- `roaring_bitmap_add_range` and `remove_range` accept `uint64_t` bounds but cast to `uint32_t`; ranges above `UINT32_MAX` or with `max - 1` overflow semantics need caller discipline.
- `roaring_bitmap_portable_deserialize` is explicitly unsafe without a byte limit; prefer `roaring_bitmap_portable_deserialize_safe`.
- Frozen serialization is platform/layout dependent, endian-sensitive, requires 32-byte alignment, and depends on exact buffer length.
- Lazy OR/XOR APIs require `roaring_bitmap_repair_after_lazy`; missing that step can leave cardinalities or containers inconsistent.
- Inplace APIs document aliasing constraints inconsistently: `and_inplace` allows `x1 == x2`, while `xor_inplace` and `andnot_inplace` require distinct operands; `or_inplace` has a TODO about aliasing.
- Iterators become invalid if the underlying bitmap is modified.

Study notes:
- Treat this chunk as the high-level contract for bitmap behavior, ownership, and binary serialization.
- Pay special attention to native vs portable vs frozen serialization: they serve different compatibility/performance goals.
- The inline `contains` path shows the core layout model: high 16 bits select a container, low 16 bits query within that container.
- Iterator state stores both global bitmap position and container-local position, including special handling for run containers.
