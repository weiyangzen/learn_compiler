# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gpu.h

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_gpu.h`
- Purpose: Public GPU control API for reset/power/counters and init/fini.
- Important symbols/config: exposes `panfrost_gpu_init/fini`, reset/power helpers, suspend IRQ helper, counter/timestamp reads, and the Amlogic quirk hook.
- Dependencies/integration/risks/study: narrow but central; most higher layers manipulate GPU state only through these declarations.
