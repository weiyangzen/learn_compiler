# Research: sources/bpf-next/drivers/mtd/nand/raw/ingenic/ingenic_ecc.c

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/ingenic_ecc.c`
- Purpose: common ECC-controller abstraction layer shared by Ingenic NAND front-end and SoC-specific ECC/BCH engines.
- Important symbols: `ingenic_ecc_calculate()` / `ingenic_ecc_correct()` are thin wrappers over `ecc->ops`; `of_ingenic_ecc_get()` resolves `ecc-engine` or deprecated `ingenic,bch-controller`; `ingenic_ecc_probe()` allocates the shared `struct ingenic_ecc`, maps registers, fetches ops from DT match data, disables hardware, gets the clock, and stores drvdata.
- Dependencies: depends on OF phandles, platform devices, and an SoC-specific `struct ingenic_ecc_ops`. Consumers must call `ingenic_ecc_release()` after `of_ingenic_ecc_get()`.
- Integration role: decouples the NAND controller driver from hardware-specific ECC register layouts and algorithms.
- Risks: `ingenic_ecc_get()` unconditionally calls `clk_prepare_enable(ecc->clk)` and ignores failures; lifetime is split across `of_find_device_by_node()`, `platform_get_drvdata()`, `put_device()`, and manual clock enable/disable, so misuse by callers would leak references or clocks.
- Study notes: this file is the bridge between DT topology and runtime ECC engine acquisition.
