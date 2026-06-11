# Research: sources/bpf-next/drivers/platform/x86/intel/int3472/discrete_quirks.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/int3472/discrete_quirks.c`
- Purpose: DMI quirk table for discrete INT3472 systems.
- Important symbols: Lenovo Miix 510 quirk setting `avdd_second_sensor = "i2c-OVTI2680:00"`.
- Dependencies/integration: consumed by `discrete.c` during probe.
- Risks/study notes: tiny file but affects regulator consumer mapping for multi-sensor power rails.
