# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/config.c

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/config.c`
Purpose: serializes, deserializes, validates, and derives UDS index configuration. Important symbols: config magic/version strings (`ALBIC`, `06.02`, `08.02`), `uds_validate_config_contents()`, `uds_write_config_contents()`, `uds_make_configuration()`, `compute_memory_sizes()`, `normalize_zone_count()`, `normalize_read_threads()`. Dependencies/integration: uses buffered I/O helpers, endian encode/decode helpers, geometry construction, logging, and CPU/thread count helpers; this is the policy layer converting user parameters into persistent index geometry/config state. Risks/study notes: version `8.02` adds remapping fields while `6.02` forces them to zero; sparse mode multiplies logical chapter count by 10 and marks 95% sparse, so storage-vs-memory scaling is encoded here, not inferred elsewhere.
