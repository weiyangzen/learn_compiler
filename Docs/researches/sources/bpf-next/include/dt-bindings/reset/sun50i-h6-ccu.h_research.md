# Research: sources/bpf-next/include/dt-bindings/reset/sun50i-h6-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun50i-h6-ccu.h`
Purpose: Allwinner H6 CCU reset IDs for a broad set of buses including EMCE/VP9, IOMMU, USB, PCIe, HDMI, and audio hub. Important symbols show the evolution to more media/security blocks and explicit `RST_PCIE_POWERUP`. Dependencies/integration: used by the H6 CCU reset provider. Risks/study notes: `POWERUP` entries are not ordinary peripheral resets and may have different sequencing requirements.
