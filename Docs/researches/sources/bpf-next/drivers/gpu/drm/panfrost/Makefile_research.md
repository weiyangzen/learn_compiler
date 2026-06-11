# Research: sources/bpf-next/drivers/gpu/drm/panfrost/Makefile

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/Makefile`
- Purpose: Build manifest for the Panfrost module.
- Important symbols/config: `panfrost-y` aggregates core driver, device/power, devfreq, GEM/shrinker, GPU, job, MMU, perfcnt, and dump objects; `obj-$(CONFIG_DRM_PANFROST) += panfrost.o` binds them under the Kconfig symbol.
- Dependencies/integration/risks/study: useful as a subsystem map; absent files like `panfrost_perfcnt.c` exist in the build even if not shown here.
