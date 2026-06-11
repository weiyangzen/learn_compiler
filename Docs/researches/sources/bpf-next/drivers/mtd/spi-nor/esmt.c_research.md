# Research: sources/bpf-next/drivers/mtd/spi-nor/esmt.c

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/esmt.c`
- Purpose: static part table for ESMT parts, mainly encoding lock/protection behavior.
- Important symbols/config: parts set `SPI_NOR_HAS_LOCK`, one also sets `SPI_NOR_SWP_IS_VOLATILE`; all visible parts advertise `SECT_4K`.
- Dependencies: same metadata path as other manufacturer files.
- Integration role: informs later core decisions such as default locking ops and optional boot-time unlock behavior.
- Risks: no custom fixups are present, so any part-specific protocol quirks must be representable by flags/SFDP alone.
- Study notes: good example of how much behavior the core derives from just `flags` plus `no_sfdp_flags`.
