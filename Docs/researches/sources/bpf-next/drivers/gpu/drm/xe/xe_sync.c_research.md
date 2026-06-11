# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sync.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sync.c`
- Purpose: Parses user sync descriptors, manages user-fence signaling, and builds dependency/completion fences for exec submissions.
- Important symbols/config: `xe_sync_entry_parse()`, `xe_sync_entry_add_deps()`, `xe_sync_entry_signal()`, `xe_sync_in_fence_get()`, and the internal `xe_user_fence` object with worker/callback-based `copy_to_user()` signaling.
- Dependencies/integration/risk/study: Integrates with DRM syncobjs, timeline syncobjs, dma-fence chains, exec queues, VMs, and ordered workqueues. Risks: user fences are signal-only and write back asynchronously into user VA space; `xe_sync_in_fence_get()` explicitly rejects input fences in the shown path and builds composite fences from queue/TLB-invalidator last fences instead.
