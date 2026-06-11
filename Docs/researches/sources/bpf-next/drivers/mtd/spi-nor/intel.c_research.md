# Research: sources/bpf-next/drivers/mtd/spi-nor/intel.c

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/intel.c`
- Purpose: static table for a small set of Intel-branded parts.
- Important symbols/config: all visible parts set `SPI_NOR_HAS_LOCK | SPI_NOR_SWP_IS_VOLATILE`.
- Dependencies: generic flash-info matching.
- Integration role: primarily configures protection semantics; no custom protocol or SFDP fixups are added here.
- Risks: with no `no_sfdp_flags`, these entries are dependent on defaults or SFDP for read/program features.
- Study notes: useful as a baseline “metadata only” manufacturer definition.
