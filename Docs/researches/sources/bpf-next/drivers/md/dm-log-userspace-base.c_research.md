# Research: sources/bpf-next/drivers/md/dm-log-userspace-base.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-log-userspace-base.c`
- Purpose: implements the `"userspace"` dirty log type, delegating mirror/cluster dirty-region state to a userspace log server via `dm_consult_userspace()`.
- Important symbols: `struct log_c` tracks target/log device, ctor argv string, region geometry, UUID/LUID identity, batched mark/clear lists, `in_sync_hint`, optional integrated-flush workqueue, and a mempool of `dm_dirty_log_flush_entry`; `userspace_ctr()` negotiates with userspace (`DM_ULOG_CTR`, `DM_ULOG_GET_REGION_SIZE`) and optionally binds a returned log device.
- Behavior/integration: dirty-log callbacks map almost 1:1 to protocol requests (`IS_CLEAN`, `IN_SYNC`, `GET_RESYNC_WORK`, `SET_REGION_SYNC`, `STATUS_*`); `userspace_flush()` batches mark/clear operations, optionally combines mark payloads with `DM_ULOG_FLUSH`, and signals `dm_table_event()` on failures.
- Risks/study notes: resilience is protocol-centric, not storage-centric. `userspace_do_request()` loops forever on `-ESRCH` until the daemon reconnects, so failure semantics depend heavily on external userspace behavior. Concurrency centers on `flush_lock`, delayed flush scheduling, and careful freeing of mempool entries after grouped sends.
