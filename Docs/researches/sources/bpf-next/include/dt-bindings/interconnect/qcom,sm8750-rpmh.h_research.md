# Research: sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8750-rpmh.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/interconnect/qcom,sm8750-rpmh.h`
Purpose: RPMh interconnect IDs for SM8750. Notable deltas are `MASTER_SOCCP_AGGR_NOC`/`SLAVE_SOCCP`, `SLAVE_EVA_CFG`, `MASTER_VIDEO_EVA`, `MASTER_VIDEO_MVP`, `SLAVE_UBWC_P`, and a reduced PCIe topology versus older parts. No dependencies beyond DT inclusion. Risks/study notes: the header is still pure numeric ABI, and feature churn across adjacent SoCs means similar names can imply different topology.
