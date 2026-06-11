# Research: sources/bpf-next/drivers/gpio/gpio-spear-spics.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-spear-spics.c`
- Purpose: exposes SPEAr system-register-controlled SPI chip-select lines as 4 output GPIOs for PL022 chip-select abstraction.
- Important symbols/config: `spear_spics` DT-programmed bitfield metadata (`perip_cfg`, `sw_enable_bit`, `cs_value_bit`, `cs_enable_mask`, `cs_enable_shift`), `use_count`, `last_off`.
- Dependencies/integration: platform driver, OF properties define register layout semantics, one MMIO resource, registers only output-capable GPIOs.
- Risks: no locking around `use_count`, `last_off`, or peripheral-config register RMW; only output direction exists; driver assumes shared register programming remains coherent across users.
- Study notes: first request enables software control and idles CS high; `set()` both selects which CS line is active and writes its logical level.
