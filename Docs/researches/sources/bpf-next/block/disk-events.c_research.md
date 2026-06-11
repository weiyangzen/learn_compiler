# Research: sources/bpf-next/block/disk-events.c

Source group: `group-000965-024a9e914a9c`
Grouped report: `Docs/researches/groups/group-000965-024a9e914a9c_research.md`

## `sources/bpf-next/block/disk-events.c`
- Provides generic disk-event polling, pending-event tracking, uevent emission, and sysfs control for devices that implement `check_events`.
- Core state lives in `struct disk_events`: block depth, pending/clearing bitmasks, per-disk polling interval, and delayed work. The work function calls back into `disk->fops->check_events()`.
- Main API: `disk_block_events()`, `disk_unblock_events()`, `disk_flush_events()`, `disk_check_media_change()`, `disk_force_media_change()`, and lifecycle helpers `disk_alloc_events()`, `disk_add_events()`, `disk_del_events()`, `disk_release_events()`.
- User-visible integration: sysfs attributes `events`, `events_async`, and `events_poll_msecs`, plus module parameter `block.events_dfl_poll_msecs`.
- Risks: blocking and clearing intentionally interact in nontrivial ways; `disk_clear_events()` ignores the normal block count and manually merges `mask` with `ev->clearing` to avoid races with `disk_flush_events()`.
- Study note: `disk_check_events()` is the center of the subsystem; it performs driver polling, updates `pending`, rearms work, bumps disk sequence numbers, and emits uevents.
