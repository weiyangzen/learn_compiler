# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v6-n4.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-v6-n4.h`
Purpose: V6 N4 PCS offsets for USB/PCIe with a small, curated surface. Important symbols are the standard bring-up controls plus `POWER_STATE_CONFIG1`, lock detect config, `REFGEN_REQ_CONFIG1`, receiver-detect delays, `RX_CONFIG`, align detect, TX/RX config, and EQ config. Dependency/integration role: version-specific register binding for N4 process PHYs. Risks/study notes: compared with V6/V7 this omits some explicit TX tuning defines, suggesting either unsupported features or reuse elsewhere; consumers must not assume feature parity from the version number alone.
