# Research: sources/bpf-next/drivers/mtd/spi-nor/micron-st.c

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/micron-st.c`
- Purpose: support Micron/ST families, including FSR-based readiness/error handling, multi-die erase behavior, and octal DTR register programming.
- Important symbols/config: `USE_FSR` gates the proprietary flag-status path; `micron_st_nor_ready()` combines SR + FSR and clears error conditions; `micron_st_nor_{two,four}_die_late_init()` set die erase opcode/count and force 4-byte mode; `mt35xu512aba_post_sfdp_fixup()` injects octal DTR read/program settings, command extension, and RDSR DTR parameters.
- Dependencies: core SR helpers, SFDP fixup path, vendor-specific volatile-register opcodes (`0x81/0x85`), and MTD readiness polling.
- Integration role: plugs non-standard readiness/error semantics into `params->ready`, and teaches the core about Micron/ST multi-die and DTR behaviors that SFDP alone may miss.
- Risks: error handling is more complex than generic SR polling because FSR errors require clearing and explicit `WRDI`; die-erase late init mutates address mode during init; multiple parts mix no-SFDP and SFDP-driven behavior, so regression surface is broad.
- Study notes: this is the most behavior-heavy manufacturer file; study it alongside `spi_nor_wait_till_ready_with_timeout()` and `spi_nor_erase_dice()` in the core.
