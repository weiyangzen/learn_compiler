# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/hash-utils.h

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/hash-utils.h`
Purpose: extracts fixed byte ranges from record names and maps them into chapter-index list/address/sample values. Important symbols: byte-offset constants, `uds_extract_*()` helpers, `uds_hash_to_chapter_delta_list()`, `uds_hash_to_chapter_delta_address()`, and `uds_name_to_hash_slot()`. Dependencies/integration: depends on `index_geometry` bit widths and `uds_record_name`; used by chapter-index and likely other index lookup paths to partition names consistently. Risks/study notes: hashing here is not a general hash function but a deterministic byte-slicing scheme over the record name, so any change to record-name format or geometry bits changes on-disk/index compatibility.
