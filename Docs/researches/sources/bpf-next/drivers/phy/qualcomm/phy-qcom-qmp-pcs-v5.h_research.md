# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v5.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v5.h`
Purpose: compact V5 PCS map for the subset of registers actually needed by the driver. Important symbols cover reset/start/power, lock detect, refgen request, selected TX gain/pre-gain, receiver detect delays, rate slew, CDR reset / `RX_CONFIG`, align detect, TX/RX config, and EQ config. Dependency/integration role: likely used with a higher-level register initialization table that only needs touched offsets, unlike the exhaustive V4 map. Risks/study notes: `QPHY_V5_PCS_CDR_RESET_TIME` and `QPHY_V5_PCS_RX_CONFIG` alias the same `0x1b0` offset, so meaning is context-dependent.
