# Research: sources/bpf-next/include/linux/soc/cirrus/ep93xx.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/cirrus/ep93xx.h`
- Purpose: shared types for EP93xx SoC identification and auxiliary regmap devices.
- Important symbols: `enum ep93xx_soc_model`, chip revision macros, `struct ep93xx_regmap_adev`, and `to_ep93xx_regmap_adev()`.
- Dependencies/integration: uses `auxiliary_bus`, `container_of`, `regmap`, `spinlock_t`, and function pointers for synchronized `write`/`update_bits`.
- Risks/study notes: the struct exposes low-level locking and write hooks directly, so users must honor its serialization model. `spinlock_t` is forward-declared before Linux headers, so include ordering is intentional.
