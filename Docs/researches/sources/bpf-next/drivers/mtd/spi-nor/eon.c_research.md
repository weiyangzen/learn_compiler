# Research: sources/bpf-next/drivers/mtd/spi-nor/eon.c

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/eon.c`
- Purpose: static part table for EON flash chips.
- Important symbols/config: `eon_nor_parts[]` enumerates JEDEC IDs, sizes, and a few `no_sfdp_flags` such as `SECT_4K` and `SPI_NOR_DUAL_READ`; `spi_nor_eon` registers the manufacturer.
- Dependencies: generic `flash_info` model from `core.h` and public SPI NOR definitions.
- Integration role: feeds `spi_nor_match_id()` / `spi_nor_match_name()` during probe so the core can seed parameters before SFDP/fixups.
- Risks: entries without explicit SFDP flags rely entirely on runtime SFDP or defaults; `en25qh256` lacks size/flags in the visible table, implying it must depend on SFDP and is more sensitive to missing/bad SFDP data.
- Study notes: this is a pure data file; compare how minimal vendors differ from richer ones with custom fixups.
