# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_irq.h

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_irq.h`
- Purpose: public interrupt-management API for the Xe driver.
- Key symbols: `XE_IRQ_DEFAULT_MSIX`, `xe_irq_init/install/suspend/resume()`, `xe_irq_enable_hwe()`, and public MSI-X request/free helpers.
- Dependencies/configuration: exports `irq_handler_t`-based interfaces to other Xe subsystems.
- Integration role: establishes the narrow contract other modules use instead of reaching into `xe->irq` internals.
- Risks/study notes: MSI-X helper exposure means other subsystems can allocate vectors, so call ordering with global install/free matters.
