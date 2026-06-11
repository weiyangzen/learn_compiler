# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sync.h

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sync.h`
- Purpose: Public sync parsing/signaling/waiting interface and user-fence helpers.
- Important symbols/config: Declares parse/add-deps/signal/wait/cleanup APIs, in-fence builder, `xe_sync_is_ufence()`, and ref/status helpers for `xe_user_fence`.
- Dependencies/integration/risk/study: Used by ioctl and submission code. Study with `xe_sync_types.h` to map each parsed sync entry field to its runtime object ownership.
