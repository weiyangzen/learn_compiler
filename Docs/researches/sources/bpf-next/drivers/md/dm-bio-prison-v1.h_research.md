# Research: sources/bpf-next/drivers/md/dm-bio-prison-v1.h

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/dm-bio-prison-v1.h`
- Purpose: Public API and data definitions for the v1 bio prison and deferred set.
- Important symbols/configuration: `struct dm_cell_key` defines range keys across virtual/physical devices; `BIO_PRISON_MAX_RANGE` and `_SHIFT` constrain valid ranges; `struct dm_bio_prison_cell` is exposed so callers can manage allocation/lifetime; deferred-set types/functions expose a second synchronization primitive.
- Dependencies/integration: Pulls in DM metadata types (`dm_block_t`, `dm_thin_id`), bios, and RB-tree definitions. Consumers allocate cells, detain bios, then release/error them later.
- Risks: Header comments are part of the behavioral contract, especially around valid range requirements and mempool allocation semantics. Callers that ignore `dm_cell_key_has_valid_range()` risk undefined prison behavior.
- Study notes: The API is intentionally low-level; understanding the comments is necessary because ownership and return-value conventions are not obvious from names alone.
