# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v7.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v7.h`
Purpose: V7 PCS map, structurally near V6 with common bring-up, tuning, and EQ controls. Important symbols mirror V6: reset/start/power, lock detect, refgen request, TX de-emphasis, pre-gain, signal-detect level, receiver-detect delays, align detect, TX/RX config, and EQ config. Dependency/integration role: allows the driver to select V7-specific offsets while reusing similar initialization logic. Risks/study notes: similarity to V6 encourages accidental reuse; treat the namespace as authoritative even when offsets happen to align.
