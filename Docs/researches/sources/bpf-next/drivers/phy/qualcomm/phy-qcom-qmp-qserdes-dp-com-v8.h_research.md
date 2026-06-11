# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-dp-com-v8.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-dp-com-v8.h`
Purpose: V8 DisplayPort-specific COM subset. Important symbols cover mode0 PLL programming only, shared clock control, `CLK_FWD_CONFIG_1`, and late status offsets `CMN_STATUS`/`C_READY_STATUS`. Dependency/integration role: specialized COM map for DP QMP PHY use, distinct from USB/PCIe V8 COM despite similar register themes. Risks/study notes: it is a partial map and DP-only; some names parallel the generic V8 COM header but live at a different block scope and should not be mixed.
