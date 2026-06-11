# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v6.h

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v6.h`
- Purpose: V6-specific DP PHY offset definitions.
- Important symbols: `QSERDES_V6_DP_PHY_VCO_DIV`, `...AUX_INTERRUPT_STATUS`, `...STATUS`.
- Dependencies/integration: combo driver uses these through `cfg->regs[QPHY_DP_PHY_*]` in V6/V6-N4 based configurations.
- Risks: like V5, correctness depends on mixing these with shared generic DP PHY registers from `phy-qcom-qmp-dp-phy.h`.
- Study notes: V6 is the baseline for several modern SoC configs in the combo driver.
