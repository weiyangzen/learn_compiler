# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/scatterlist.c

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/scatterlist.c`
Selftests scatterlist construction and iteration helpers. It synthesizes `sg_table`s with varying segment-size patterns (`one`, `grow`, `shrink`, `random`, page-size-based random), then validates page order and segment lengths through three iteration APIs: `for_each_sg`, `for_each_sg_page`, and `for_each_sgt_page`; `igt_sg_alloc()` checks `sg_alloc_table()`, and `igt_sg_trim()` validates `i915_sg_trim()`. Dependencies are kernel scatterlist APIs, prime-number iteration, PRNG state, and i915 selftest timeout utilities; integration role is coverage for iterator correctness and trimming behavior across fragmented/coalesced tables. Risks: depends on contiguous `struct page` availability in the sparse memmap case and uses timeouts/randomization, so environment can affect test reachability.
