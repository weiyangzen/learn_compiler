# Research: sources/bpf-next/drivers/mtd/parsers/parser_trx.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/parser_trx.c`
Purpose: parser for TRX firmware containers, exposing inner subpartitions like `loader`, `linux`, and `rootfs`/`ubi`. Important symbols: `TRX_MAGIC`, `UBI_EC_MAGIC`, `trx_header`, `parser_trx_data_part_name()`, and DT override `brcm,trx-magic`. Dependencies/integration: parser name `"trx"`, OF compatible `"brcm,trx"`, called when another parser assigns `parts[i].types = { "trx", NULL }`. Risks/study notes: it trusts header offsets without validating `length`/CRC, sizes are inferred from next offset or full partition end, and the return value is `i` after reuse as both parse index and loop counter.
