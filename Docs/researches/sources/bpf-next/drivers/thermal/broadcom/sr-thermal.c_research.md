# Research: sources/bpf-next/drivers/thermal/broadcom/sr-thermal.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/broadcom/sr-thermal.c`
- Purpose: Stingray multi-sensor thermal driver reading fixed temperature registers for up to six TMONs.
- Important symbols: `SR_TMON_TEMP_BASE(id)`, `SR_TMON_MAX_LIST`, `struct sr_tmon`, `struct sr_thermal`, `sr_get_temp()`, `brcm,tmon-mask` property parsing.
- Dependencies/integration: uses a memory resource mapped with `devm_memremap()`, then registers one OF thermal zone per enabled TMON bit.
- Risks/study notes: temperatures are read directly with no calibration or validity checks in this file; probe clears each enabled temperature register to zero before use, implying a hardware contract not explained here; `crit_temp` and `max_crit_temp` fields are present but unused in the visible code.
