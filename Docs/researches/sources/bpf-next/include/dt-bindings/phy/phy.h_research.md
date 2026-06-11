# Research: sources/bpf-next/include/dt-bindings/phy/phy.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/phy/phy.h`
Purpose: generic PHY framework type and polarity constants. Important symbols: `PHY_TYPE_*` across SATA/PCIe/USB/UFS/DP/XPCS/SGMII/etc. and polarity selectors `PHY_POL_*`. Dependencies/integration: shared broadly by DT bindings for generic PHY consumers/providers. Risks/study notes: this is cross-subsystem vocabulary, so stability matters; adding new `PHY_TYPE_*` values affects many bindings.
