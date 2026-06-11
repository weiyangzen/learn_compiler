# Research: sources/bpf-next/drivers/gpu/drm/gma500/power.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/power.c`
- Purpose: driver power-management glue around runtime PM and suspend/resume sequencing for display and PCI state.
- Key symbols/config: `gma_power_init()` stores APM/OSPM bases, calls chip PM hook, and currently pins runtime PM on with `pm_runtime_get()`; `gma_power_suspend()/resume()` combine IRQ handling, display save/restore, PCI save/restore, and GTT/GEM resume; `gma_power_begin()/end()` are the standard wrappers around hardware access.
- Dependencies/integration/risks: used broadly across display code before MMIO access; chip-specific hooks come from `psb_ops`. Important risk: file comments explicitly say runtime PM support is broken and works around it by permanently holding a PM reference until unload.
