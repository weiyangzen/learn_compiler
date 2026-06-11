# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v3.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v3.h`
Purpose: much richer QMP V3 PCS offset table covering TX magnitude/de-emphasis, power-state transitions, LFPS behavior, equalization timing, BIST/PRBS/fixed-pattern generation, debug/status, and autonomous mode support. Important symbols include the `TXMGN_*` and `TXDEEMPH_*` families, `LOCK_DETECT_CONFIG1..4`, `FLL_*`, `BIST_*`, `PRBS_*`, `PCS_STATUS*`, and endpoint-refclk delay/count registers. Dependency/integration role: this is the main V3 PCS surface for USB/PCIe tuning and diagnostics, enabling one driver to program both performance and test features. Risks/study notes: the map is large and highly timing-sensitive; same functional names recur across later generations but at different offsets, so cross-version copy/paste is dangerous.
