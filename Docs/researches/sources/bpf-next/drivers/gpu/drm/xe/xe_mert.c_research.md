# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_mert.c

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mert.c`
- Purpose: handles MERT initialization, LMTT invalidation completion, and MERT-generated interrupt processing.
- Key symbols: `xe_mert_init_early()` initializes the spinlock/completion state; `xe_mert_invalidate_lmtt()` triggers a hardware invalidate and waits; `mert_handle_cat_error()` decodes category errors; `xe_mert_irq_handler()` completes invalidation waits and processes CAT errors.
- Dependencies/configuration: root-tile only, depends on MERT MMIO registers, Xe wedging, and SR-IOV logging helpers.
- Integration role: supplements GT-side LMTT invalidation on platforms with standalone MERT hardware and surfaces catastrophic address-translation faults.
- Risks/study notes: timeout is fixed at `HZ/4`; unexpected CAT error codes wedge the device; invalidation state is edge-triggered by `tlb_inv_triggered`, so missed IRQs would stall callers until timeout.
