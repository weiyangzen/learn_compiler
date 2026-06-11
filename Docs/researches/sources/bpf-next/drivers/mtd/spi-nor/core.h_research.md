# Research: sources/bpf-next/drivers/mtd/spi-nor/core.h

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/core.h`
- Purpose: internal SPI NOR core header defining operation templates, flags, parameter structures, fixup hooks, erase/OTP models, and internal helpers shared across the subsystem.
- Important symbols/config: `enum spi_nor_option_flags` drives runtime behavior; `struct spi_nor_flash_parameter` is the central mutable capability/config object; `struct flash_info` is per-part static metadata; `struct spi_nor_fixups` defines customization hooks; SPI mem op macros like `SPI_NOR_READID_OP`, `SPI_NOR_WREN_OP`, `SPI_NOR_SECTOR_ERASE_OP` standardize transactions.
- Dependencies: includes `sfdp.h`; relies on public `linux/mtd/spi-nor.h` types such as `struct spi_nor`, `enum spi_nor_protocol`, hwcaps, and opcodes.
- Integration role: this is the contract between core logic, SFDP parsing, debugfs, OTP support, and manufacturer-specific part tables/fixups.
- Risks: operation-template macros are ABI-critical because the whole subsystem assumes they encode the right `spi_mem_op` phase directions; `SPI_NOR_RDSR2_OP` visibly uses `SPI_MEM_OP_DATA_OUT`, which is suspicious for a read path and worth verifying against callers.
- Study notes: learn the layering from `flash_info` (static facts) to `spi_nor_flash_parameter` (resolved runtime config). The `*_fixups` hooks explain how broken/incomplete SFDP data is corrected without forking core logic.
