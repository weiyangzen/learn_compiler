# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_mert.h

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mert.h`
- Purpose: public MERT API and state type.
- Key symbols: `struct xe_mert`, `xe_mert_init_early()`, `xe_mert_invalidate_lmtt()`, `xe_mert_irq_handler()`.
- Dependencies/configuration: only meaningful under `CONFIG_PCI_IOV`; non-IOV builds get only an empty IRQ-handler stub here.
- Integration role: lets LMTT/IRQ code interact with MERT without exposing MMIO details.
- Risks/study notes: only the IRQ handler is stubbed in the non-IOV branch in this header excerpt, so other callers are expected to be compiled out elsewhere.
