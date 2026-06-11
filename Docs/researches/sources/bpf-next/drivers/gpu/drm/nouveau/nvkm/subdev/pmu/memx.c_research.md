# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/memx.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/memx.c`
- Purpose: header-style implementation of PMU MEMX scripting support, batching register operations into PMU-executed scripts.
- Important symbols/deps: `struct nvkm_memx`, `nvkm_memx_init/fini`, `nvkm_memx_wr32/wait/nsec/train/...`; depends on PMU messaging constants like `PROC_MEMX` and shared PMU data-segment access registers.
- Integration/risk/study notes: commands are cached in `c.data[64]` and flushed by `memx_out()`. File is unusual because it is a `.c` guarded like a header; sequencing is fragile, some commands force immediate flush because “fuc can't handle multiple,” and `nvkm_memx_fini()` ignores send errors when `exec` is true.
