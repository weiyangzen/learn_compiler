# Research: sources/bpf-next/drivers/staging/media/ipu7/Makefile

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/Makefile`
- Purpose: object composition for the IPU7 modules.
- Important symbols/configuration: `intel-ipu7-objs` for core/bus/dma/mmu/buttress/cpd/syscom/boot, `intel-ipu7-isys-objs` for ISYS-facing pieces, both under `CONFIG_VIDEO_INTEL_IPU7`.
- Integration role: shows the architectural split between shared IPU7 infrastructure and the ISYS functional block.
- Risks: no PSYS-specific module is listed here in the visible subset, so this subset is infrastructure-heavy and ISYS-focused.
- Study notes: use this file to identify primary compilation units and subsystem boundaries quickly.
