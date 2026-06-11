# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/config.h

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/config.h`
Purpose: declares the high-level indexer configuration object and on-disk config struct layouts. Important symbols: `struct uds_configuration`, defaults like `DEFAULT_VOLUME_INDEX_MEAN_DELTA`, `DEFAULT_CACHE_CHAPTERS`, `MAX_ZONES`, and packed structs `uds_configuration_8_02` / `6_02`. Dependencies/integration: links geometry, indexer parameters, and buffered I/O-facing serialization. Risks/study notes: on-disk structs are versioned explicitly; `offset`/`size`/`bdev` are runtime config, while serialized content focuses on geometry and nonce.
