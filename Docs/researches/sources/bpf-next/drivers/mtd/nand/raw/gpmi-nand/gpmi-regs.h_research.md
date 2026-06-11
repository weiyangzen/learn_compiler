# Research: sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/gpmi-regs.h

Source group: `group-002338-db2192affa78`
Grouped report: `Docs/researches/groups/group-002338-db2192affa78_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/gpmi-regs.h`
- Purpose: register map and bitfield helpers for the GPMI controller block.
- Important symbols/config: offsets for CTRL/ECC/TIMING/STAT/DEBUG registers and encoder macros such as `BF_GPMI_CTRL0_*`, `BF_GPMI_ECCCTRL_*`, `BF_GPMI_CTRL1_*`, and timing field helpers.
- Integration role: used by `gpmi-nand.c` to construct DMA PIO words, program timing registers, configure BCH mode, and interpret READY/BUSY status.
- Dependencies: some field macros depend on `GPMI_IS_MX23(x)` and related type predicates for chip-specific bit layouts.
- Risks/study notes: this header encodes subtle MX23 vs MX28+ differences (`LOCK_CS`, chip-select width, READY source); errors here would manifest as broken command sequencing or timing rather than compile-time failures.
