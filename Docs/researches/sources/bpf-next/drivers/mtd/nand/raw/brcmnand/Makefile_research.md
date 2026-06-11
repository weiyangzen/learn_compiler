# Research: sources/bpf-next/drivers/mtd/nand/raw/brcmnand/Makefile

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/Makefile`
- Purpose: build rules for the Broadcom BRCMNAND core and glue drivers.
- Important configuration: link order is explicitly documented as significant so more specific glue drivers precede generic ones; `brcmnand.o` is the core module behind `CONFIG_MTD_NAND_BRCMNAND`.
- Integration role: separates core controller logic from per-platform registration shims like `iproc_nand.o`, `bcmbca_nand.o`, `bcm6368_nand.o`, `brcmstb_nand.o`, and `bcma_nand.o`.
- Study notes: the comment indicates symbol/link-resolution sensitivity across glue drivers.
