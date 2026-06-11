# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-ln-shrd-v5.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-ln-shrd-v5.h`
Purpose: tiny V5 lane-shared header exposing one shared receive PI control offset. Important symbol is `QSERDES_v5_LN_SHRD_UCDR_PI_CTRL2`. Dependency/integration role: supplements other V5 TX/RX maps when one control register moved into a shared lane block. Risks/study notes: unusual lowercase `v5` in the macro name breaks surrounding naming consistency and could complicate grep-based discovery.
