# Research: sources/bpf-next/drivers/gpu/drm/mgag200/Makefile

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/Makefile`
Purpose: object manifest for the mgag200 driver. Important symbols/config: `mgag200-y` enumerates per-chip implementations, DDC, mode, and VGA/BMC glue; `obj-$(CONFIG_DRM_MGAG200)` builds the aggregate module. Dependencies/integration: reflects the driver’s split between shared core (`drv`, `mode`, `vga`, `ddc`) and chip-specific PLL/register setup files. Risks/study notes: the per-variant source list is the quickest map of supported G200 generations in this subset.
