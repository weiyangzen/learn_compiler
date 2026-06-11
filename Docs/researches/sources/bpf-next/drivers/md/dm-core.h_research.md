# Research: sources/bpf-next/drivers/md/dm-core.h

Source group: `group-002077-ea39303db7b1`
Grouped report: `Docs/researches/groups/group-002077-ea39303db7b1_research.md`

## `sources/bpf-next/drivers/md/dm-core.h`
Purpose: internal device-mapper core header shared by `dm.c`, `dm-rq.c`, and `dm-table.c`. It defines core runtime structures and flags that targets should not directly dereference, but target code in this subset depends on the surrounding contracts.

Important symbols/configuration:
- `struct mapped_device`: suspend/table/type locks, live table pointer, queue/disk objects, deferred bio queues, event machinery, stats, mempools, and various feature flags.
- `struct dm_table`: target array/indexing, queue mode, device list, event callback, mempools, integrity/flush capability flags.
- `struct dm_io` and `struct dm_target_io`: per-original-bio and per-clone-bio tracking used by DM core for splitting/cloning/accounting/requeue.
- Limits/constants: `DM_RESERVED_MAX_IOS`, `DM_MAX_TARGETS`, `DM_MAX_TARGET_PARAMS`, `DM_TABLE_MAX_DEPTH`.
- Flag enums include mapped-device state bits (`DMF_*`) and I/O flags (`DM_IO_*`, `DM_TIO_*`).

Dependencies:
- Block layer internals (`blk-mq`, crypto profile, tracepoints), DM public headers, IMA hooks.

Integration role:
- Explains why targets can rely on services like per-I/O private data, remapped-I/O accounting, deferred bios during suspend, and status/event propagation.
- Inline helpers like `dm_message_test_buffer_overflow()` and `dm_table_get_target()` support core-side orchestration around targets.

Risks:
- This header is explicitly internal; target code must treat `mapped_device`/`dm_table` as opaque outside sanctioned helpers.
- The abundance of state flags and queue modes means behavior often depends on core-side suspend/requeue context not visible in target files.

Study notes:
- For this subset, the useful takeaway is structural context: DM core owns cloning/splitting/accounting, while targets plug into `ctr/map/end_io/status/message`.
- `ti->accounts_remapped_io`, `ti->per_io_data_size`, flush/discard counters in target code map onto the core machinery declared here.
