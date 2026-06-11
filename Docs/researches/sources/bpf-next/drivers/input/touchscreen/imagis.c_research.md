# Research: sources/bpf-next/drivers/input/touchscreen/imagis.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/imagis.c`
- Purpose: Imagis IST30xx/IST3038x touchscreen driver supporting several protocol variants via a small chip-properties table.
- Important symbols: `imagis_properties` selects register commands, chip ID, protocol-B behavior, and touch-key support; IRQ handler reads interrupt message, then per-finger coordinate words and optional key states.
- Dependencies/integration: regulator bulk supplies `vdd`/`vddio`, DT-only chip matching, input open/close controlling power and IRQ enable, and touchscreen size must come from properties.
- Risks/study notes: driver will fail probe if `touchscreen-size-x/y` are absent; I2C reads are retried but still emit errors per attempt; protocol-B changes coordinate addressing semantics materially.
