# Research: sources/bpf-next/drivers/mtd/nand/raw/ingenic/Kconfig

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/Kconfig`
- Purpose: Kconfig entry points for Ingenic NAND and ECC/BCH support.
- Important symbols: `MTD_NAND_JZ4780` enables the main Ingenic NAND controller driver; hidden `MTD_NAND_INGENIC_ECC` gates common ECC support; `MTD_NAND_JZ4740_ECC`, `MTD_NAND_JZ4725B_BCH`, and `MTD_NAND_JZ4780_BCH` build SoC-specific ECC engines.
- Dependencies: the main NAND driver requires `MIPS || COMPILE_TEST` and `JZ4780_NEMC`; ECC engine options are only visible inside `if MTD_NAND_JZ4780`.
- Integration role: selects whether the common NAND front-end can bind to a separate ECC engine exposed through DT.
- Risks: the menu structure ties all three ECC engine drivers to `MTD_NAND_JZ4780`, even though two are for older SoCs; that is a build/config coupling worth checking when studying enablement paths.
- Study notes: module names are documented here (`jz4740-ecc`, `jz4725b-bch`, `jz4780-bch`).
