# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/mm.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/mm.h`
Generic block allocator used across VRAM, notifier heaps, and tags. `struct nvkm_mm` maintains node/free lists; APIs initialize/finalize regions, allocate from head/tail, free, and dump; inline helpers compute heap size, contiguity, address, and span. Integration role is small-footprint allocator infrastructure. Study note: non-contiguous allocations are represented by linked `nvkm_mm_node::next`, so callers must not assume single-span nodes.
