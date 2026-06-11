# Research: sources/bpf-next/drivers/pci/ats.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/ats.c`
- Purpose: PCIe ATS/PRI/PASID capability management for the PCI core.
- Important symbols: `pci_ats_init()`, `pci_prepare_ats()`, `pci_enable_ats()`, `pci_disable_ats()`, `pci_ats_queue_depth()`, plus PRI helpers under `CONFIG_PCI_PRI` and PASID helpers under `CONFIG_PCI_PASID`.
- Dependencies/integration: capability offsets are cached in `struct pci_dev` (`ats_cap`, `pri_cap`, `pasid_cap`), then standard config-space accessors program the control/status registers. VF behavior is explicitly tied to PF state via `pci_physfn()`.
- Risks/study notes: many paths enforce spec constraints rather than just capability presence, e.g. ATS blocked for untrusted devices, PASID requiring ACS RR/UF, PRI expecting `STOPPED`, PF-before-VF sequencing, and page-shift validation. Restoration helpers imply these states must survive reset/resume flows elsewhere.
