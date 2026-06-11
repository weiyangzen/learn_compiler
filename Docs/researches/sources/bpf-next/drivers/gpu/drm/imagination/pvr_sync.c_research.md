# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_sync.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_sync.c`
- Purpose: syncobj/timeline-syncobj submission support for collecting signal ops, caching updated fences across batched jobs, and translating waits into scheduler dependencies.
- Important symbols: `pvr_check_sync_op()`, `pvr_sync_signal_array_collect_ops()`, `pvr_sync_signal_array_update_fences()`, `pvr_sync_signal_array_push_fences()`, `pvr_sync_add_deps_to_job()`, `pvr_sync_add_dep_to_job()`.
- Dependencies: DRM syncobj API, GPU scheduler, dma-fence unwrap helpers, xarray, queue-native fence detection via `pvr_queue_fence_is_ufo_backed()`.
- Integration role: bridges the userspace sync-op array in `drm_pvr_sync_op` to internal job scheduling and later syncobj signaling.
- Risks: correctness depends on deduplicating `<handle,point>` pairs; native-fence unwrap path intentionally waits on scheduled fences instead of completion fences; WARN-based `-EINVAL` paths signal internal inconsistency.
- Study notes: signal ops are collected first into an xarray cache so later wait ops in the same submission can observe newly produced fences before they are pushed back into syncobjs.
