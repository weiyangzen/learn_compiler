# Research: sources/bpf-next/drivers/mtd/spi-nor/issi.c

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/issi.c`
- Purpose: ISSI/PMC part table plus fixups for broken 4-byte addressing advertisement, alternative 4K erase opcode, and quad-enable defaults.
- Important symbols/config: `is25lp256_post_bfpt_fixups()` forces `addr_nbytes = 4` when BFPT incorrectly says 3-byte-only; `pm25lv_nor_late_init()` rewrites 4K erase opcode to `SPINOR_OP_BE_4K_PMC`; manufacturer `default_init` sets quad-enable to `spi_nor_sr1_bit6_quad_enable`.
- Dependencies: BFPT constants, erase map internals, core fixup lifecycle.
- Integration role: compensates for both legacy no-SFDP chips and SFDP-advertised chips with incorrect BFPT contents.
- Risks: late mutation of erase opcodes walks the resolved erase map and assumes 4K erase types were already populated; correctness depends on prior map initialization.
- Study notes: this file shows all three common fixup phases: manufacturer default init, per-part post-BFPT, and per-part late init.
