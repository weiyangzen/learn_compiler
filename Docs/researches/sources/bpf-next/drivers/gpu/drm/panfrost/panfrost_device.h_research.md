# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_device.h

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_device.h`
- Purpose: Central Panfrost type and contract header.
- Important symbols/config: defines `panfrost_device`, `panfrost_mmu`, per-file private state, compatible data (`num_supplies`, PM domains, PM feature bits, GPU quirks), hardware feature storage, and the full Panfrost exception enum mirrored to userspace.
- Dependencies/integration/risks/study: nearly every source includes this; study `panfrost_device` fields to understand ownership boundaries: DRM base, clocks/regulators/reset, job/MMU/perfcnt, shrinker, devfreq, and reset workqueue are all rooted here.
