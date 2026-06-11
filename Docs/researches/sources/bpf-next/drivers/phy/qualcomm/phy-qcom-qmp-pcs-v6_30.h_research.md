# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v6_30.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v6_30.h`
Purpose: V6.30 PCIe PCS delta header. Important symbols include changed `LOCK_DETECT_CONFIG2`, `G3S2_PRE_GAIN`, `RX_SIGDET_LVL`, `ALIGN_DETECT_CONFIG7`, `TX_RX_CONFIG`, `TX_RX_CONFIG2`, and `EQ_CONFIG4/5`. Dependency/integration role: adapts the generic driver to another offset-shifted PCS revision. Risks/study notes: this is explicitly PCIe-only in the comment; the appearance of `ALIGN_DETECT_CONFIG7` indicates register layout expansion compared with earlier variants.
