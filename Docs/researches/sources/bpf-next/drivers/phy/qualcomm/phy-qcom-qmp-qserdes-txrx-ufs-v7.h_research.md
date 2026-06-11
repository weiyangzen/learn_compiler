# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-ufs-v7.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-ufs-v7.h`
Purpose: UFS-specific V7 TX/RX lane subset, extending the V6 idea with more rate4 SA/SB mode words and `SIGDET_CAL_TRIM`. Important symbols include TX resistance/lane mode/DCC control and RX UCDR tuning, termination bandwidth, equalization/offset adaptors, interface mode, extensive rate2/rate3/rate4 mode tables, `DLL0_FTUNE_CTRL`, and signal-detect calibration trim. Dependency/integration role: supports newer UFS PHY generations where lane tuning tables expanded. Risks/study notes: the file uses uneven spacing/casing but the main technical point is the much larger rate4 configuration surface.
