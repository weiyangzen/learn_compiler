# Research: sources/bpf-next/include/linux/blkdev.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/blkdev.h`
Purpose: top-level block device core header defining `gendisk`, `request_queue`, queue limits/features, queue/disk helpers, block device operations, plugging, zoned-device helpers, and many user-facing block-core APIs.

Important symbols/configuration: capability/flag enums for disks (`GENHD_FL_*`), integrity checksum IDs, block open modes (`BLK_OPEN_*`), `struct gendisk`, queue feature/flag bitmasks (`BLK_FEAT_*`, `BLK_FLAG_*`), `struct queue_limits`, `struct request_queue`, queue state flags (`QUEUE_FLAG_*`), core helpers for queue flags and zoning, queue-limits transactional update API (`queue_limits_start_update`, commit/cancel), discard/zeroout/secure erase helpers, plugging API (`blk_plug` and callbacks), `struct block_device_operations`, I/O accounting helpers, and atomic-write/zoned/integrity convenience functions.

Dependencies: major aggregation header over `blk_types.h`, `bio.h`, `device.h`, workqueues, timers, RCU, xarray, UUIDs, sbitmap, lockdep, zoned block, PM, and optional inline encryption.

Integration role: umbrella interface tying together BIOS, request queues, disks, sysfs/debugfs exposure, queue limits negotiation, holder/opening logic, zoned semantics, and driver callbacks. Most block drivers and many filesystems include this directly or transitively.

Risks: many helpers are config-sensitive and return plausible neutral values when features are disabled; callers must not confuse “unsupported” with “empty”. Queue limit updates require locking/freeze discipline. Zoned helpers depend on queue limits and optional zone plug infrastructure; misuse can break write ordering. Queue and disk structures have many lifetime and synchronization fields exposed only by convention here.

Study notes: treat `queue_limits` as the hardware contract, `request_queue` as the live execution object, and `gendisk` as device-model/public identity. The header is broad; following those three centers helps.
