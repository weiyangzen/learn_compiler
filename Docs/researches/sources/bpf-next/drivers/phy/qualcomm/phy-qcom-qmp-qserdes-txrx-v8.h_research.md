# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v8.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v8.h`
Purpose: V8 generic lane subset for 2025 hardware. Important TX symbols include drive/emphasis, resistance codes, bias/high-Z/polarity, five lane-mode registers, `RCV_DETECT_LVL_2`, and PI_QEC; RX symbols expose UCDR base/fast-lock controls, SVS FO gain, EQ adaptor, VGA/GM, signal detect, two RX mode banks, DFE/DCC/VTH, and signal-detect calibration controls. Dependency/integration role: versioned lane map for baseline V8 programming, likely supplemented by protocol-specific or LALB headers. Risks/study notes: the published V8 set is smaller than V5/V5_5nm, so protocol-specific extensions are probably essential for full tuning.
