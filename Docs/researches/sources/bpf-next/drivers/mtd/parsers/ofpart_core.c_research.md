# Research: sources/bpf-next/drivers/mtd/parsers/ofpart_core.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/ofpart_core.c`
Purpose: core DT partition parser supporting modern `"fixed-partitions"` bindings plus quirked Broadcom/Linksys variants and legacy `"partitions"`/`"partition-names"` bindings. Important symbols: `parse_fixed_partitions()`, `parse_ofoldpart_partitions()`, `fixed_partitions_quirks`, `parse_ofpart_match_table`, and compatibility-based post-parse hooks. Dependencies/integration: uses `mtd_get_of_node()`, child `partitions` node or direct subnodes, reads `reg`, `label`/`name`, `read-only`/`lock`/`slc-mode`, and registers parsers `"fixed-partitions"` and `"ofoldpart"`. Risks/study notes: direct-child fallback intentionally skips nodes with `compatible`, has a compatibility workaround for bad `#size-cells = <0>`, and error handling is strict for dedicated partition nodes but permissive for legacy direct-child layouts.
