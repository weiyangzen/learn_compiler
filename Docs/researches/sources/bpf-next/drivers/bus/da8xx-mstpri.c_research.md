# Research: sources/bpf-next/drivers/bus/da8xx-mstpri.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bus/da8xx-mstpri.c`
- Purpose: board-specific programming of DA8xx master-priority registers to improve bus arbitration behavior.
- Important symbols/config: register/bitfield descriptor table `da8xx_mstpri_priority_list[]`; board override table currently only for `"ti,da850-lcdk"`; `da8xx_mstpri_probe()` maps registers and writes hardcoded priority values.
- Dependencies/integration: platform driver matched by `"ti,da850-mstpri"`; uses `of_machine_is_compatible()` to select board presets rather than DT properties or sysfs knobs.
- Risks/study notes: intentionally policy-heavy and not generalized; priority writes are static board hacks, so this is configuration code more than a reusable arbitration framework.
