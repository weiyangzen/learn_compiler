# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_ggtt.c

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ggtt.c`
Purpose: implements GGTT allocation, early/late init, GGTT PTE programming, BO/node insertion/removal, invalidation, hole reporting, SR-IOV VF assignment/save/load, and test/debug helpers. Important symbols: `struct xe_ggtt`/`xe_ggtt_node` internals, platform-specific `xe_ggtt_pt_ops`, `xe_ggtt_init_early()/init()`, `xe_ggtt_insert_bo(_at)`, `xe_ggtt_insert_node(_transform)`, `xe_ggtt_remove_bo()`, `xe_ggtt_invalidate()`, `xe_ggtt_shift_nodes()`, SR-IOV helpers under `CONFIG_PCI_IOV`. Dependencies/integration: relies on DRM MM, runtime PM, BO validation/mapping, TLB invalidation, WOPCM/GUC GGTT bounds, device PAT settings, and tile/GT workarounds. Risks/study notes: early GGTT is usable for GuC-visible mappings before scratch/initial clear exists; node removal can be deferred onto a dedicated workqueue if runtime PM is inactive; certain platforms require periodic dummy MMIO writes while updating GGTT (`Wa_22019338487`); GGTT base can shift for VF recovery while node `base.start` stays unchanged, so callers must use `xe_ggtt_node_addr()`.
