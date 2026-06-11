# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_irq.c

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_irq.c`
- Purpose: central interrupt setup, reset, dispatch, suspend/resume, and MSI/MSI-X plumbing for the Xe driver.
- Key symbols: top-level handlers `xelp_irq_handler()`, `dg1_irq_handler()`, and `vf_mem_irq_handler()`; engine interrupt programming in `xe_irq_enable_hwe()`; reset/postinstall flows in `xe_irq_reset()` and `xe_irq_postinstall()`; MSI-X vector management through the `xe_irq_msix_*` helpers.
- Dependencies/configuration: ties together GT engine IRQ routing, display IRQs, hw-error IRQs, GuC/GSC/PXP, I2C, MERT, SR-IOV VF memirq mode, PCI IRQ vector APIs, and per-platform MMIO register layouts.
- Integration role: selects the correct interrupt model for bare metal vs VF and MSI vs MSI-X; owns the global `xe->irq.enabled` gate and is the place where cross-subsystem interrupt side effects are sequenced.
- Risks/study notes: many version/platform branches (`GRAPHICS_VERx100`, memirq, MSI-X, VF/PF) make this easy to regress; DG1 path includes a DPC containment all-ones MMIO guard; engine identity decode is spin-wait based; MSI-X uses an `xarray` allocator for both fixed and dynamic vectors, so lifetime bugs would be global.
