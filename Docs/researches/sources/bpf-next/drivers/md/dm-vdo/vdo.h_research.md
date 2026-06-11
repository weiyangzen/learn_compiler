# Research: sources/bpf-next/drivers/md/dm-vdo/vdo.h

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/vdo.h`
- Purpose: primary public/internal header for VDO runtime objects, threading layout, notifier state, statistics atoms, and exported control helpers.
- Important symbols/configuration: `enum notifier_state`; `struct vdo_thread` with per-thread `is_read_only`, listener chain, and allocation registration; `struct atomic_statistics`/`atomic_bio_stats`; `struct read_only_notifier`; `struct thread_config`; the large `struct vdo` object aggregating geometry, layout, zones, pools, packer, journal, stats, and admin state.
- Inline policy: `vdo_uses_bio_ack_queue()` exposes whether bio acknowledgements use a separate queue based on `device_config->thread_counts.bio_ack_threads`.
- Dependencies: includes `admin-state.h`, `encodings.h`, `funnel-workqueue.h`, `packer.h`, `physical-zone.h`, `statistics.h`, `thread-registry.h`, `types.h`, plus Linux atomics/list/spinlock/completion APIs.
- Integration role: establishes the ABI between `vdo.c`, `vio.*`, queueing code, and other VDO subsystems. Function declarations show the main management surface: construction, persistence, read-only control, stats, thread assertions, and zone lookup.
- Risks: `struct vdo` is broad and mutable, so thread ownership conventions matter more than type boundaries; several fields are only safe on specific threads but that policy lives mostly in comments/assert helpers rather than types.
- Study notes: read this header before `vdo.c`; the data layout explains most cross-module interactions and which helpers are intended to be globally callable.
