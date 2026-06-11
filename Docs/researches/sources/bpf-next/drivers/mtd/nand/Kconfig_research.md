# Research: sources/bpf-next/drivers/mtd/nand/Kconfig

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/Kconfig`
- Purpose: top-level NAND subsystem configuration menu, including raw NAND, SPI NAND, OneNAND, and ECC-engine selection.
- Important symbols/config: `MTD_NAND_CORE` is the base tristate; `MTD_NAND_ECC` gates generic ECC support; software engines are `MTD_NAND_ECC_SW_HAMMING`, `MTD_NAND_ECC_SW_HAMMING_SMC`, `MTD_NAND_ECC_SW_BCH`; hardware engines are `MTD_NAND_ECC_MXIC`, `MTD_NAND_ECC_MEDIATEK`, `MTD_NAND_ECC_REALTEK`.
- Dependencies/integration: pulls submenus from `onenand/`, `raw/`, and `spi/`. Hardware ECC options depend on MMIO/DMA/platform symbols and select `MTD_NAND_ECC`.
- Risks: configuration semantics matter: enabling a specific ECC engine only builds support; actual runtime selection still depends on device-tree/user configuration and engine matching in the core.
- Study notes: this file is the feature matrix for the code in `ecc.c`, `ecc-sw-*`, and SoC-specific ECC drivers.
