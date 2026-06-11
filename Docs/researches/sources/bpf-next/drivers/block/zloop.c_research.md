# Research: sources/bpf-next/drivers/block/zloop.c

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/zloop.c`
Purpose: zoned loopback block driver that models each zone as one backing file, with a misc control device for `add`/`remove` operations and full zone-management semantics. Important symbols: `zloop_options`, `zloop_device`, `zloop_zone`, `zloop_cmd`, zone-state helpers (`zloop_do_open_zone`, `zloop_mark_full/empty`, `zloop_update_seq_zone`), async I/O path (`zloop_do_rw`, `zloop_rw`, `zloop_queue_rq`, `zloop_complete_rq`), and control path (`zloop_parse_options`, `zloop_ctl_add/remove`, `zloop_ctl_write`). Dependencies/integration: uses blk-mq zoned features, VFS file operations/truncate/xattr/stat APIs, workqueues for request execution, IDR for device IDs, and miscdevice control plane `/dev/zloop-control`.

Risks/study notes: correctness depends on zone condition/write-pointer bookkeeping across failures; sequential-zone writes mark `ZLOOP_ZONE_SEQ_ERROR` and later repair state from file size. Ordered zone append is implemented by pre-reserving the write pointer in `zloop_queue_rq()`, while normal append/write advances it later under locks; read the `wp_lock` and `open_zones_lock` ordering comments carefully. Device restore/discard-write-cache support relies on per-file `user.zloop.wp` xattrs and directory/file naming conventions (`cnv-%06u`, `seq-%06u`), so this file effectively defines the on-disk ABI for recreated devices.
