# Research: sources/bpf-next/include/linux/mfd/da9062/registers.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/da9062/registers.h`
- Purpose: comprehensive DA9062AA register and bitfield definition header, also reused for DA9061 family support where applicable.
- Important symbols: device/variant IDs, page selector behavior, full register map from status/IRQ/GPIO through regulator, DVC, RTC, sequencer, configuration, and GP-ID space; each register is paired with `*_SHIFT` and `*_MASK` field macros.
- Dependencies/integration: included by the DA9062 core and likely all DA9062 family child drivers; this is the authoritative on-chip ABI.
- Risks: very large field surface with many near-identical buck/LDO sections means copy/paste mistakes are hard to spot. Page-based addressing (`DA9062_I2C_PAGE_SEL_SHIFT`, `PAGE_CON`) means access helpers elsewhere must handle paging correctly. Variant handling depends on `DEVICE_ID` and `VARIANT_ID` constants staying aligned with probe logic.
- Study notes: read in subsystem slices: IRQ/status first, then GPIO, regulators/DVC, RTC, sequencer, configuration, and finally identification. The consistent `SHIFT`/`MASK` style makes automated field helpers practical.
