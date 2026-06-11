# Research: sources/bpf-next/include/linux/mfd/lochnagar.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/lochnagar.h`
Purpose: core shared definitions for Cirrus Logic Lochnagar audio boards. Important symbols: `enum lochnagar_type`, `struct lochnagar` with device/regmap/type and an `analogue_config_lock`, core register addresses for software reset and firmware IDs, device/revision bit masks in the reset register, and `lochnagar_update_config()` prototype. Dependencies/integration: parent state is shared by Lochnagar1/2-specific register headers and child audio/control drivers. Risks/study notes: the dedicated analogue-config mutex suggests some register updates must be serialized with hardware processing; callers should not bypass it. The file is intentionally small because model-specific routing/mux definitions live in separate headers.
