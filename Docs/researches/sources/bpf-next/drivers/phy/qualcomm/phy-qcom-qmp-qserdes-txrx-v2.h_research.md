# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v2.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v2.h`
Purpose: V2 generic TX/RX lane register map for early QMP PHYs. Important TX symbols cover drive/emphasis, slew, interface select, resistance-code tuning, polarity, lane modes, and interface mode; RX symbols cover UCDR gains, fast-lock, PI controls, term bandwidth, VGA/EQ adaptation, signal detect, RX band/interface mode, and two `RX_MODE_*` words. Dependency/integration role: base lane programming contract for V2 PHY drivers. Risks/study notes: this is substantially smaller than later TXRX maps, so features like deep DFE or multi-rate mode blocks are absent and should not be backported mentally.
