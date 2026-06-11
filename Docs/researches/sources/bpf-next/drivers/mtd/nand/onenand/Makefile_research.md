# Research: sources/bpf-next/drivers/mtd/nand/onenand/Makefile

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/onenand/Makefile`
- Purpose: build wiring for OneNAND core and platform-specific support.
- Important symbols/config: `onenand-objs = onenand_base.o onenand_bbt.o` form the main core, enabled by `CONFIG_MTD_ONENAND`. Separate platform modules are `generic.o`, `onenand_omap2.o`, and `onenand_samsung.o`.
- Dependencies/integration: maps directly to the Kconfig symbols in `onenand/Kconfig`.
- Risks: none in code logic; it mainly tells you that generic platform glue is distinct from the shared OneNAND core object.
- Study notes: use this file to separate “core OneNAND implementation” from “platform attachment layer”.
