# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v4.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v4.h`
Purpose: V4 USB/PCIe PCS offsets, reorganized around status/debug first, then control, FLL, lock detect, BIST/pattern generation, TX/RX tuning, and EQ configuration. Important symbols include `PCS_STATUS1..7`, `INSIG_*`/`OUTSIG_*`, `POWER_STATE_CONFIG1/2`, `LOCK_DETECT_CONFIG1..6`, `G12S1_*`, `G3S2_*`, `ALIGN_DETECT_CONFIG*`, and `EQ_CONFIG1..5`. Dependency/integration role: provides the versioned PCS layout that later drivers use for PCIe/USB generation-specific link training parameters. Risks/study notes: several features move relative to V3 and naming shifts from per-voltage/de-emphasis sets toward more grouped TX/EQ controls; readers should treat V4 as a new layout, not a small delta.
