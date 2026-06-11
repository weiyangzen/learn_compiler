# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_ct_types.h

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_ct_types.h`
- Declares the transport data structures: per-CTB runtime state (`guc_ctb_info`, `guc_ctb`), printable snapshots, CT state enum, debug dead-CT tracking, and the full `struct xe_guc_ct`.
- Fields worth tracking are the two CTBs (`h2g`/`g2h`), `fast_lock` vs `lock`, `fence_lookup`, workqueues/waitqueues, message staging buffers, and debug fast-request history.
- Integration role is foundational for all CT code; reading this first helps make the send/receive/credit logic in `xe_guc_ct.c` much more legible.
