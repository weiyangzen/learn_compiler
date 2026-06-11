# Research: sources/bpf-next/include/linux/mfd/da9062/core.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/da9062/core.h`
- Purpose: high-level core header for DA9061/DA9062 PMIC support.
- Important symbols: `enum da9062_compatible_types`, separate logical IRQ enums for DA9061 and DA9062, and `struct da9062` containing device, regmap, regmap-IRQ state, and chip type.
- Dependencies/integration: depends on interrupts and the companion register header `da9062/registers.h`. The split IRQ enums encode the smaller DA9061 feature set versus DA9062.
- Risks: DA9061 and DA9062 share one core struct but have different IRQ inventories; child code must branch on `chip_type` rather than assuming the DA9062 superset. The compatibility enum starts at `1`, which is harmless but unusual if used as array index elsewhere.
- Study notes: this file is intentionally thin; the real hardware surface is in `registers.h`, while this file defines the polymorphic top-level driver model.
