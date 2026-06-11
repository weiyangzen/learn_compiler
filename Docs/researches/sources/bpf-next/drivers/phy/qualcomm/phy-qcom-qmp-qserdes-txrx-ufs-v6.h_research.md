# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-ufs-v6.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-ufs-v6.h`
Purpose: UFS-specific V6 TX/RX lane subset. Important TX symbols are lane resistance code and `FR_DCC_CTRL`; RX symbols emphasize UCDR fast-lock/FO/SO tuning across higher gears, term bandwidth, equalization/offset adaptors, interface mode, many gear-specific `RX_MODE_RATE*_*` words, and `DLL0_FTUNE_CTRL`. Dependency/integration role: provides the lane-level differences needed for UFS PHY initialization, likely alongside shared V6 COM/PCS headers. Risks/study notes: UFS gear naming is implicit in rate suffixes, so correlating table values to HS gear levels requires outside driver context.
