# Research: sources/bpf-next/include/soc/spacemit/ccu.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/spacemit/ccu.h`
- Purpose: shared auxiliary-device wrapper for SpacemiT CCU reset-controller children.
- Important symbols: `struct spacemit_ccu_adev` with embedded `auxiliary_device` and `regmap`, plus `to_spacemit_ccu_adev()`.
- Dependencies: `<linux/auxiliary_bus.h>` and `<linux/regmap.h>`.
- Integration role: common object type for modular clock/reset drivers using a shared syscon/regmap backend.
- Risks: casting helper assumes correct embedding; no validation exists.
- Study notes: foundational plumbing header for the two SpacemiT syscon headers below.
