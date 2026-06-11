# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v8.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v8.h`
Purpose: V8 COM register map for 2025 hardware, again centered on shared PLL/clock controls but with reduced published surface and farther-out status offsets. Important symbols include per-mode SSC step sizes, CP/PLL RC/CC controls, divider starts, VCO tune values, `PLL_SPARE_FOR_ECO`, auto-gain adjustment, `CMN_STATUS` at `0x2c8`, and `C_READY_STATUS` at `0x2f0`. Dependency/integration role: common-block register namespace for V8 USB/PCIe PHYs. Risks/study notes: status registers moved much farther from the main cluster, implying larger block layout changes; formatting is inconsistent in a few defines but offsets remain explicit.
