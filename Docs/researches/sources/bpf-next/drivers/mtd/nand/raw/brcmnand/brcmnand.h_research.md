# Research: sources/bpf-next/drivers/mtd/nand/raw/brcmnand/brcmnand.h

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/brcmnand.h`
- Purpose: shared core/glue header for Broadcom BRCMNAND.
- Important symbols: `struct brcmnand_soc` declares SoC callback hooks for interrupt control, data-bus preparation, flash-cache reads, and alternate register I/O; `struct brcmnand_io_ops` defines the non-MMIO register transport used by BCMA glue.
- Endianness helpers: `brcmnand_readl()`/`brcmnand_writel()` abstract MIPS big-endian vs normal relaxed I/O behavior; `BRCMNAND_NON_MMIO_FC_ADDR` is a sentinel offset for special flash-cache access paths.
- Integration role: provides the minimal interface needed by the core and all glue drivers, plus exported `brcmnand_probe()` / `brcmnand_remove()` and PM ops.
- Study notes: the static inline helpers make SoC hooks effectively optional; if `ops` is present, the core routes register accesses through it.
