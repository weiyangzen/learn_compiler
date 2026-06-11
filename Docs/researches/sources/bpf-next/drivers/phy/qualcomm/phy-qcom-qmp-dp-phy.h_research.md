# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy.h

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy.h`
- Purpose: common DP PHY register and bit definitions shared across QMP DP implementations.
- Important symbols: generic DP PHY config/AUX registers (`QSERDES_DP_PHY_CFG*`, `...PD_CTL`, `...MODE`, `...AUX_CFG0-9`), COM bias bits, TX swing/pre-emphasis masks with mux-enable bits, power-down bits, and AUX error mask bits.
- Dependencies/integration: central contract for `phy-qcom-qmp-combo.c`; version-specific headers only fill in the additional offset deltas.
- Risks: many macros are raw hex constants rather than `BIT()`/`GENMASK()` forms, so field structure is less obvious during review.
- Study notes: if tracing DP bring-up, this header explains most magic values written in AUX init, power-down sequencing, and swing selection.
