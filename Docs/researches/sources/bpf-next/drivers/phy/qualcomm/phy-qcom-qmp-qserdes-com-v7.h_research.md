# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v7.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v7.h`
Purpose: V7 COM map, almost a sibling of V6 with largely matching structure and offsets. Important symbols cover per-mode SSC sizing, CP/PLL RC/CC controls, divider starts, shared clock/PLL setup, common config/misc/mode, auto-gain adjustment, and status registers. Dependency/integration role: provides the shared clock/PLL programming layout for V7 hardware while letting the rest of the driver reuse V6-like logic. Risks/study notes: compared with V6, some trim and adaptive registers are absent from this header, so the effective feature surface may be smaller or sourced elsewhere.
