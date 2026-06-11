# Research: sources/bpf-next/drivers/mtd/nand/raw/atmel/Makefile

Source group: `group-002335-7cf115d4b8ac`
Grouped report: `Docs/researches/groups/group-002335-7cf115d4b8ac_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/atmel/Makefile`
- Minimal build glue for the Atmel raw NAND stack: enabling `CONFIG_MTD_NAND_ATMEL` builds both the controller module and the PMECC helper module.
- Important symbols/config: `obj-$(CONFIG_MTD_NAND_ATMEL) += atmel-nand-controller.o atmel-pmecc.o`, with `atmel-nand-controller-objs := nand-controller.o` and `atmel-pmecc-objs := pmecc.o`.
- Risks/study notes: no runtime logic is visible here; the main value is understanding that PMECC is built alongside the controller rather than being an optional separate Kconfig in this file.
