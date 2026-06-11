# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v5_20.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-txrx-v5_20.h`
Purpose: V5.20 TX/RX delta map concentrating on changed lane-mode, UCDR, DFE, adaptive-threshold, signal-detect, mode-table, and margining offsets. Important symbols include moved TX lane control fields and a dense RX set for per-rate UCDR gains, AUX thresholds, IDAC SA offset, DFE enables, TX-adaptation thresholds, mode words for rates 0/1/2/3, margin thresholds, and Q-PI intrinsic bias. Dependency/integration role: revision-specific overlay for V5.20 hardware. Risks/study notes: compared with full V5, this header is curated around what the driver touches; absent symbols do not imply absent hardware.
