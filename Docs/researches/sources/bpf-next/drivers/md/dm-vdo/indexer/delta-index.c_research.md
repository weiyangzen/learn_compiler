# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/delta-index.c

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/delta-index.c`
Purpose: core implementation of the variable-length, delta-encoded key/value index used for volume and chapter indexing, including mutable in-memory zones and immutable packed page views. Important symbols: Huffman-style coding setup `compute_coding_constants()`, initialization/reset/save/restore APIs, immutable page verification, bitfield movers (`get_field`, `move_bits*`), iterator/search APIs, mutation APIs (`uds_put_delta_index_entry()`, `uds_remove_delta_index_entry()`), and stats/sizing helpers. Dependencies/integration: depends on config constants, buffered readers/writers, logging, allocation, timing, and indexer types; this file is the main storage engine behind chapter indexes and likely volume-index structures. Risks/study notes: extremely layout- and ordering-sensitive code with custom bit packing, guard lists/bytes, collision records carrying full names, and costly rebalance paths when list growth exceeds local slack; immutable pages accept either little- or big-endian headers, which is unusual and worth remembering during forensic/debug work.
