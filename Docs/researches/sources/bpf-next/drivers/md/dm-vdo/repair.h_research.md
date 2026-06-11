# Research: sources/bpf-next/drivers/md/dm-vdo/repair.h

Source group: `group-002089-e8282f9a7c92`
Grouped report: `Docs/researches/groups/group-002089-e8282f9a7c92_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/repair.h`
Purpose: minimal public header for repair/replay entry points.

Important symbols/configuration: exports `vdo_replay_into_slab_journals()` for allocator-scoped slab replay and `vdo_repair()` for top-level recovery/rebuild orchestration. Includes only `types.h`, so callers depend on forward declarations from the wider codebase.

Dependencies: intentionally thin; concrete behavior lives entirely in `repair.c`.

Integration role: this is the hook surface used during VDO load/recovery. One function is the admin-thread entry for whole-device repair, the other is a callback-style helper used as slab allocators are loaded.

Risks: none in the header itself beyond the fact that semantics are non-obvious without `repair.c`; callers must already satisfy threading/completion expectations established there.

Study notes: use this header mainly as a map of externally visible repair operations; the substantive protocol is in `repair.c`.
