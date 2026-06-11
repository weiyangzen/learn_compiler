# Research: sources/bpf-next/drivers/mtd/parsers/tplink_safeloader.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/tplink_safeloader.c`
Purpose: parser for TP-Link Safeloader partition tables stored as a text blob at a DT-specified flash offset. Important symbols: `safeloader_cmn_header`, `mtd_parser_tplink_safeloader_read_table()`, `partitions-table-offset`, `TPLINK_SAFELOADER_MAX_PARTS`. Dependencies/integration: reads the table offset from the MTD node or its `partitions` child, parses lines with `sscanf("partition %64s base 0x%llx size 0x%llx")`, duplicates per-partition names, and provides a cleanup hook. Risks/study notes: input format is brittle and unvalidated beyond `sscanf`, header `size` drives allocation directly, and names/offsets/sizes come entirely from flash text.
