# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/pci.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/pci.c`
- Purpose: tiny PCI helper layer for ASPM management.
- Important symbols/integration: `mt76_pci_disable_aspm()` reads link control on device and parent, tries `pci_disable_link_state()`, then falls back to manually clearing `PCI_EXP_LNKCTL_ASPMC`; `mt76_pci_aspm_supported()` is really a “currently enabled” check rather than capability discovery. Risks/study notes: return semantics are narrow, and both functions depend on parent bridge state matching device state.
