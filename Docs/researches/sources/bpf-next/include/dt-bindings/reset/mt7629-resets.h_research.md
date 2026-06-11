# Research: sources/bpf-next/include/dt-bindings/reset/mt7629-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mt7629-resets.h`
Purpose: MediaTek MT7629 reset ID map for multiple reset domains: `INFRACFG`, `PERICFG`, PCIe, SSUSB, and ETH. Important symbols are the domain-prefixed numeric IDs such as `MT7629_INFRA_*`, `MT7629_PERI_*`, `MT7629_PCIE*_*`, and `MT7629_ETHSYS_*`; numbering is sparse and domain-local rather than globally contiguous. Dependencies/integration: header-only DT binding constants consumed by MT7629 DTS reset specifiers and the matching reset-controller driver. Risks/study notes: do not mix IDs across domains; PCIe/USB/Ethernet resets use separate numbering spaces, and missing values imply hardware bit positions, not omissions to “fix.”
