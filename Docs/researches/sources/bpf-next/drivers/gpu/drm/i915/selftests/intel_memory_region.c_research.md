# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/intel_memory_region.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/intel_memory_region.c`
Purpose: mock/live/perf tests for memory-region allocation policy, contiguity, IO aperture behavior, LMEM creation/clearing, CPU/GPU read-write correctness, and memcpy bandwidth.

Important symbols/configuration: mock tests cover fill, reserve, contiguous allocations, non-power-of-two buddy regions, max SG segment splitting, and IO-size partitioning; live tests cover LMEM object creation at various page sizes, CPU-cleared allocation semantics, GPU writes via migrate/copy contexts, and CPU writes; perf test `_perf_memcpy()` benchmarks copy methods across all memory-region/type pairs.

Dependencies/integration: couples region allocator/buddy manager, GEM region/LMEM objects, TTM buddy resources, migrate engine helpers, mock region/device/file/context utilities, and selftest random/flush helpers.

Risks: many tests assume LMEM exists or specific mapping capabilities; region reservation and contiguous-allocation logic are sensitive to fragmentation and page-size alignment; perf numbers are informational and hardware-dependent.

Study notes: this file is the clearest visible spec for i915 memory-region expectations: contiguous vs non-contiguous semantics, mappable-IO partitioning, SG segment limits, and LMEM correctness from both CPU and GPU paths.
