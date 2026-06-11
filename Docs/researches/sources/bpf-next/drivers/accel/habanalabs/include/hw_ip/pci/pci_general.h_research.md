# Research: sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/pci/pci_general.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/hw_ip/pci/pci_general.h`
- Purpose: generic PCI config-space sideband access definitions and revision IDs.
- Important symbols: ELBI config-space MMIO offsets, control/status bits, and `enum hl_revision_id`.
- Dependencies/integration: likely used by low-level PCI-side register access code before or alongside normal PCI config ops.
- Risks/study notes: manual status polling via `PCI_CONFIG_ELBI_STS_MASK` is error-prone; revision IDs are an ABI contract for feature gating elsewhere.
