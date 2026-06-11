# Research: sources/bpf-next/drivers/md/dm-log.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-log.c`
- Purpose: core dirty-region-log framework plus built-in `"core"` and `"disk"` log types used by mirrored DM targets.
- Important symbols: registration list `_log_types`, `dm_dirty_log_create()/destroy()`, and shared `struct log_c` containing region geometry, clean/sync/recovering bitsets, sync mode, and optional disk-log metadata (`log_dev`, header buffer, `dm_io_request`).
- Behavior/integration: `get_type()` supports module autoload naming like `dm-log-<type>` with dash truncation fallback; `create_log_context()` allocates bitsets and, for disk logs, persistent header/bitmap IO state; core callbacks maintain in-memory bitsets, while disk callbacks persist them via `dm_io()` and flush ordering.
- Risks/study notes: the code mixes volatile clean/sync state and persistent recovery metadata, so study `touched_cleaned/touched_dirtied/flush_failed` carefully. Disk failure handling intentionally degrades to “assume out-of-sync” and emits table events. Bitset operations and region-size validation are the conceptual core.
