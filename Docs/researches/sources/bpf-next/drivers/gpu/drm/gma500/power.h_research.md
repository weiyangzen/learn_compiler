# Research: sources/bpf-next/drivers/gpu/drm/gma500/power.h

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/power.h`
- Purpose: public header for the power-management helpers.
- Key symbols/config: declares init/uninit, suspend/resume entry points, and `gma_power_begin()/end()`.
- Dependencies/integration/risks: included by most MMIO-touching files to guard register access.
