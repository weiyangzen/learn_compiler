# Research: sources/bpf-next/drivers/mtd/nand/raw/brcmnand/iproc_nand.c

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/iproc_nand.c`
- Purpose: iProc-specific glue for BRCMNAND, mainly adapting interrupt signaling and APB endianness mode around FIFO/cache accesses.
- Important symbols: `struct iproc_nand_soc` adds IDM/ext MMIO bases and a spinlock; `iproc_nand_intc_ack()` and `_set()` translate generic ctlrdy handling; `iproc_nand_apb_access()` flips `IPROC_NAND_APB_LE_MODE` depending on CPU endianness and whether parameter-page or ordinary NAND data is being accessed.
- Dependencies: named resources `"iproc-idm"` and `"iproc-ext"`, DT match `"brcm,nand-iproc"`, and the generic BRCMNAND core.
- Integration role: supplies SoC callbacks to `brcmnand_probe()` so the shared core can use the correct interrupt and bus-access semantics.
- Risks/study notes: APB mode changes are lock-protected because both interrupt control and FIFO endian mode share the IDM register; parameter-page accesses deliberately differ from normal data accesses on big-endian systems.
