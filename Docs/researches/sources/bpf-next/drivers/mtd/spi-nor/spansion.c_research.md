# Research: sources/bpf-next/drivers/mtd/spi-nor/spansion.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/spansion.c`
- Purpose: vendor backend for Spansion/Cypress SPI-NOR parts. It defines part tables plus vendor-specific fixups for status clearing, address mode selection, page size, ECC behavior, quad enable, and octal DTR transitions.
- Important symbols: `USE_CLSR`/`USE_CLPEF` select the sticky-error clear opcode stored in `struct spansion_nor_params`; `cypress_nor_sr_ready_and_clear*()` turns vendor status bits into generic ready/error handling; `cypress_nor_set_addr_mode_nbytes()` infers current 3-byte vs 4-byte mode by cross-checking `RDSR` vs `RDAR`; `s25fs256t_fixups`, `s25hx_t_fixups`, `s28hx_t_fixups`, `s25fs_s_nor_fixups` patch broken or incomplete SFDP/BFPT descriptions.
- Dependencies: relies heavily on generic SPI-NOR core hooks from `core.h` and `linux/mtd/spi-nor.h` such as `spi_nor_read_any_reg()`, `spi_nor_write_any_volatile_reg()`, `spi_nor_read_id()`, SFDP fixup callbacks, protocol enums, and `SPI_MEM_OP` helpers.
- Integration role: this file plugs into the manufacturer dispatch via `spi_nor_spansion`, and its `late_init`/`post_bfpt`/`post_sfdp` hooks override default core behavior for parts whose SFDP tables, addressing mode, erase opcodes, or xSPI metadata are insufficient.
- Risks: much of the logic assumes vendor register maps are accurate and readable under the current protocol; failures during mode switching or address-mode detection can strand the device in an unexpected protocol/address state. Several fixups intentionally override SFDP-advertised values, so regressions can appear if future parts reuse IDs with different behavior.
- Study notes: the key pattern is “generic core plus targeted post-SFDP repair.” Read the file in three layers: common helpers, family-specific fixups, then `spansion_nor_parts[]` entries that opt specific chips into those behaviors.
