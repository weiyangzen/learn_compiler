# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v5_20.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v5_20.h`
Purpose: partial V5.20 PCS variant map for moved or newly relevant registers. Important symbols include `INSIG_*_CTRL7`, `LOCK_DETECT_CONFIG1/2`, `G3S2_PRE_GAIN`, `ALIGN_DETECT_CONFIG1/2`, and `EQ_CONFIG2/4/5`. Dependency/integration role: supplements a base V5/V4-style programming model for a narrower hardware revision. Risks/study notes: the header is intentionally incomplete, so register coverage must come from another compatible map; offsets for align/EQ blocks differ from plain V5.
