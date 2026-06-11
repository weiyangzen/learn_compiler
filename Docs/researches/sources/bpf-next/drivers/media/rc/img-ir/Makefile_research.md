# Research: sources/bpf-next/drivers/media/rc/img-ir/Makefile

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/Makefile`
- Purpose: object composition for the ImgTec IR driver family.
- Important symbols: `img-ir-y`, conditional additions for raw/hw/protocol objects, and final `img-ir.o`.
- Dependencies: directly keyed by `CONFIG_IR_IMG*`.
- Integration role: builds a single module/object from core plus whichever decode paths are enabled.
- Risks: none in logic; composition is conventional.
- Study notes: protocol objects are only added when hardware decode support is selected, matching Kconfig constraints.
