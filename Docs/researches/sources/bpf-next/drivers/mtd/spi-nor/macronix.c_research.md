# Research: sources/bpf-next/drivers/mtd/spi-nor/macronix.c

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/macronix.c`
- Purpose: Macronix part table plus rich protocol fixups, especially 4-byte opcode quirks and octal DTR enable/disable sequences through CR2 registers.
- Important symbols/config: `MXIC_NOR_OP_RD_CR2/WR_CR2`, `MXIC_NOR_ADDR_CR2_MODE/DC`, and `MXIC_NOR_REG_DOPI_EN` define the vendor register interface; `mx25l25635_post_bfpt_fixups()` infers 4B-opcode support from BFPT fast-read 4-4-4 support; `macronix_qpp4b_post_sfdp_fixups()` restores missing 4-byte QPP support; `macronix_nor_set_octal_dtr()` toggles DOPI and validates by rereading JEDEC ID.
- Dependencies: SPI mem generic register helpers, BFPT fields, per-part fixup hooks.
- Integration role: provides vendor-specific mode switching and SFDP corrections while reusing the generic core transaction model.
- Risks: octal DTR mode changes are stateful and validated via ID readback; failures leave protocol transitions partially applied unless reset/restore paths recover cleanly. The JEDEC-ID doubling check is vendor-specific and must stay aligned with hardware behavior.
- Study notes: follow `macronix_nor_late_init()` to see how manufacturer hooks inject both address-mode and octal-DTR handlers into the generic core.
