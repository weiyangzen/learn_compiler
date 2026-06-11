# Research: sources/bpf-next/include/linux/soc/marvell/silicons.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/marvell/silicons.h`
- Purpose: small helper for Marvell silicon-family detection.
- Important symbols: `CN20K_CHIPID` and `is_cn20k(struct pci_dev *pdev)`.
- Dependencies/integration: arm64-only meaningful implementation checks `pdev->subsystem_device & 0xFF`.
- Risks/study notes: this is a very narrow match on subsystem-device low byte; callers should treat it as family detection, not full SKU discrimination.
