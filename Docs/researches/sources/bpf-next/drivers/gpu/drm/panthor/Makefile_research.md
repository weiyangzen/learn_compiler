# Research: sources/bpf-next/drivers/gpu/drm/panthor/Makefile

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/Makefile`
- Purpose: build manifest for Panthor object aggregation.
- Important symbols/config: `panthor-y` lists the core compilation units; `obj-$(CONFIG_DRM_PANTHOR)` emits `panthor.o`; `CFLAGS_panthor_gpu.o := -I$(src)` gives `panthor_gpu.c` local include path access.
- Integration role: reflects the driver’s major subsystems: device, FW, GPU, MMU, power, scheduler, GEM, heap, devfreq.
- Study notes: only `panthor_gpu.o` gets extra include flags here, likely for local trace/header generation needs.
