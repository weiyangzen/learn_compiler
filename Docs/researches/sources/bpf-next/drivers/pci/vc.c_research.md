# Research: sources/bpf-next/drivers/pci/vc.c

Source group: `group-002964-3ab0c1be9f54`
Grouped report: `Docs/researches/groups/group-002964-3ab0c1be9f54_research.md`

## `sources/bpf-next/drivers/pci/vc.c`
- Purpose: save/restore and re-enable PCI Virtual Channel capability state across reset/power transitions.
- Important symbols:
  - `pci_vc_do_save_buffer()`: central routine that sizes, saves, or restores VC/VC9/MFVC capability content, including port arbitration tables and per-VC control registers.
  - `pci_vc_load_arb_table()` / `pci_vc_load_port_arb_table()`: request hardware reload of arbitration tables and wait for completion.
  - `pci_vc_enable()`: re-enables a VC, coordinating both ends of the link by matching VC IDs with the upstream device when possible.
  - Public entry points: `pci_save_vc_state()`, `pci_restore_vc_state()`, `pci_allocate_vc_save_buffers()`.
  - `vc_caps[]`: supported extended capability types (`MFVC`, `VC`, `VC9`).
- Dependencies: PCI extended capability access, negotiation-status polling (`pci_wait_for_pending()`), PCIe link topology, and generic ext-cap save buffer infrastructure.
- Integration role: one slice of PCI device state preservation, specifically for advanced VC arbitration/control config that is not covered by generic BAR/MSI save logic.
- Risks:
  - Buffer layout must exactly match capability structure sizing; the code reuses the same walker for sizing and save/restore to reduce drift.
  - Restore ordering matters: port control first, tables next, per-VC control last, with explicit table reloads and negotiation waits.
  - Upstream-link coordination is best-effort; missing/mismatched link-side capabilities fall back to downstream-only enable.
- Study notes: this file is mostly about preserving opaque hardware tables; understanding the two arbitration-table types is the key.
