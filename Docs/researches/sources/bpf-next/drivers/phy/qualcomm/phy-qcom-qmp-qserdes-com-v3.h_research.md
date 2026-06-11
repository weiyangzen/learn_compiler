# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v3.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v3.h`
Purpose: V3 COM register map, similar to V2 but with layout changes and explicit common trim registers. Important symbols include `CMN_IETRIM`, `CMN_IPTRIM`, grouped lock compare registers, divider start values, integrator loop tuning, VCO controls, common mode/config/rate override, and debug/status outputs. Dependency/integration role: shared PLL programming surface for all V3 PHY consumers. Risks/study notes: the file begins with a blank line before the SPDX comment, likely harmless but stylistically inconsistent; offset order differs substantially from V2 even for same-named functions.
