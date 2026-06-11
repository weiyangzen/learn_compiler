# Research: sources/bpf-next/drivers/gpu/drm/nova/Makefile

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nova/Makefile`
- Purpose: build glue for Nova.
- Important symbols/deps: `obj-$(CONFIG_DRM_NOVA) += nova.o`.
- Integration/risk/study notes: the Rust module compiles into a single top-level `nova.o` unit.
