# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-ln-shrd-v6.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-ln-shrd-v6.h`
Purpose: V6 lane-shared register subset focused on RX clocking, DFE enable, TX adaptation thresholds, multi-rate RX mode words, coarse margin thresholds, and summer calibration speed mode. Important symbols are `RXCLK_DIV2_CTRL`, `RX_Q_EN_RATES`, `DFE_DAC_ENABLE1`, `TX_ADAPT_POST_THRESH*`, `RX_MODE_RATE_0_1_B*`, and `RX_MARG_COARSE_THRESH*`. Dependency/integration role: supports PHYs where some RX/tuning controls live in a lane-shared block rather than per-lane RX space. Risks/study notes: partial by design; mapping lane-shared vs per-lane ownership is necessary before diagnosing tuning behavior.
