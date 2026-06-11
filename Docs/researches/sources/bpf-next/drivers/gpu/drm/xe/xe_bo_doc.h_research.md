# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_bo_doc.h

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_bo_doc.h`
- Purpose: in-tree design documentation for Xe BO behavior.
- Important symbols/configuration: no code, but it defines the intended model for kernel/user/private/external BOs, validation, runtime eviction, suspend/resume handling, and future work.
- Dependencies: conceptually tied to TTM, VM bind/rebind flow, migration engine usage, and pinned-kernel-BO policy.
- Integration role: explains why code in `xe_bo.c` and `xe_bo_evict.c` pins kernel BOs, uses contiguous memory, performs rebinds after moves, and splits early/late restore.
- Risks: documentation may lag implementation; visible code already contains newer concepts like purgeable BOs and config-specific CCS handling that this doc does not cover.
- Study notes: useful for intent and historical rationale, especially around pinned VRAM save/restore and the private vs external BO split.
