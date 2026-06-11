# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_bo_types.h

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_bo_types.h`
- Purpose: defines the concrete `struct xe_bo` layout and related BO constants.
- Important symbols/configuration: `struct xe_bo` fields for TTM base, placement arrays, GGTT nodes, vmap/kmap, client tracking, user attributes, PXP key, CCS metadata, purgeability state, backup/parent links, and delayed-free node.
- Dependencies: TTM/DRM GPUVA types, `xe_device_types`, `xe_ggtt_types`, SR-IOV constants, `iosys_map`.
- Integration role: this is the shared state container touched across BO, VM, GGTT, client accounting, devmem/SVM, PM suspend, and shrinker paths.
- Risks: many fields have implicit lock/lifetime rules only documented in comments or helper APIs; `madv_purgeable` is lock-protected state, and backup/parent ownership is asymmetric.
- Study notes: map fields back to `xe_bo.c` users. `backup_obj`, `pinned_link`, `vram_userfault_link`, `bb_ccs[]`, and `madv_purgeable` each correspond to a distinct subsystem path.
