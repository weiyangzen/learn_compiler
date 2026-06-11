# Research: sources/bpf-next/drivers/mtd/nand/raw/brcmnand/bcm6368_nand.c

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/bcm6368_nand.c`
- Purpose: BCM6368 SoC glue for the generic BRCMNAND core, mainly handling controller-ready interrupt register semantics.
- Important symbols: `struct bcm6368_nand_soc` extends `brcmnand_soc` with an interrupt MMIO base; `bcm6368_nand_intc_ack()` and `_set()` translate generic ctlrdy ack/enable into BCM6368 register operations.
- Dependencies: `brcmnand.h` core APIs, DT match `"brcm,nand-bcm6368"`, and named MMIO resource `"nand-int-base"`.
- Integration role: initializes SoC callbacks, disables/acks interrupts, then delegates to `brcmnand_probe()`.
- Risks/study notes: only controller-ready interrupt is handled; other status bits are intentionally ignored/masked.
