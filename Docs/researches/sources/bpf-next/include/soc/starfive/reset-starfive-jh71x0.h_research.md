# Research: sources/bpf-next/include/soc/starfive/reset-starfive-jh71x0.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/starfive/reset-starfive-jh71x0.h`
- Purpose: auxiliary-device wrapper for StarFive JH71x0 reset controller subdevices.
- Important symbols: `struct jh71x0_reset_adev` containing MMIO base and `auxiliary_device`; macro `to_jh71x0_reset_adev`.
- Dependencies: `<linux/auxiliary_bus.h>`, `<linux/compiler_types.h>`, `<linux/container_of.h>`.
- Integration role: type-safe-ish container glue for separating reset functionality into an auxiliary device.
- Risks: macro cast is unchecked and depends on correct embedding/layout.
- Study notes: functionally analogous to the NPCM and SpacemiT helper headers.
