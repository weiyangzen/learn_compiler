# Research: sources/bpf-next/drivers/mtd/spi-nor/sfdp.c

Source group: `group-002347-150832895c07`
Grouped report: `Docs/researches/groups/group-002347-150832895c07_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/sfdp.c`
- Purpose: parses JESD216 SFDP data to derive flash density, address width, read/program/erase capabilities, erase maps, 4-byte instruction tables, xSPI profile data, and volatile-register layout.
- Important symbols/config: `spi_nor_parse_sfdp()` is the entry point; `spi_nor_parse_bfpt()` resolves base capabilities and quad-enable/address-mode/soft-reset semantics; `spi_nor_parse_smpt()` builds non-uniform erase maps; `spi_nor_parse_4bait()` converts to 4-byte opcode sets; `spi_nor_parse_profile1()` adds 8D-8D-8D details; `spi_nor_parse_sccr{,_mc}()` capture volatile register offsets and octal-DTR volatility.
- Dependencies: heavy use of `sfdp.h` bit definitions, `spi_nor_read_data()`/temporary opcode overrides, Linux `sort()`, memory allocation, and the fixup hooks in manufacturers/parts.
- Integration role: this is the subsystem’s dynamic-discovery engine; the rest of the core mostly consumes the resolved `nor->params` and `nor->flags`.
- Risks: many parsers temporarily rewrite `nor` transaction fields to read SFDP or SMPT detectors; optional-table parsers intentionally fail soft, so subtle device capability loss can degrade silently. Non-uniform erase correctness depends on sorting erase types and masks consistently.
- Study notes: read in stages: BFPT first, then SMPT/4BAIT, then xSPI/SCCR. The fixup callbacks are intentionally interleaved: `post_bfpt` before optional tables finish, `post_sfdp` after all parsing.
