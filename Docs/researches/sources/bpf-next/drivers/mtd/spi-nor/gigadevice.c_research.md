# Research: sources/bpf-next/drivers/mtd/spi-nor/gigadevice.c

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/gigadevice.c`
- Purpose: GigaDevice part table plus a BFPT-era compatibility fixup for `gd25q256`.
- Important symbols/config: `gd25q256_post_bfpt()` switches quad-enable method to `spi_nor_sr1_bit6_quad_enable` for JESD216 v1.0 BFPTs; `gd25q256` also sets `SPI_NOR_4B_OPCODES` via `fixup_flags`.
- Dependencies: BFPT version info from `sfdp.h`, core quad-enable helpers, and manufacturer fixup plumbing.
- Integration role: corrects older SFDP revisions that do not encode quad-enable requirements while still letting later revisions use generic parsing.
- Risks: same JEDEC name spans multiple generations (`C/D/E`) differentiated only by BFPT revision, so correct behavior depends on reliable SFDP parsing.
- Study notes: this file is a good example of targeted `post_bfpt` repair rather than broad late init.
