# Research: sources/bpf-next/drivers/mtd/nand/raw/brcmnand/bcmbca_nand.c

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/bcmbca_nand.c`
- Purpose: BCMBCA platform glue for BRCMNAND with custom interrupt control and safer flash-cache reads.
- Important symbols: `bcmbca_nand_intc_ack()`/`_set()` manage controller-ready bits; `bcmbca_read_data_bus()` chooses `memcpy()` only when both source and destination satisfy architecture alignment requirements, otherwise falls back to `memcpy_fromio()`.
- Dependencies: named MMIO resource `"nand-int-base"`, DT match `"brcm,nand-bcm63138"`, and `brcmnand_probe()`.
- Integration role: injects SoC callbacks plus a specialized data-bus reader into the core.
- Risks/study notes: alignment logic exists specifically because ordinary `memcpy()` may issue incompatible accesses against the NAND cache window.
