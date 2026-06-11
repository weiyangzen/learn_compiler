# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v5.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v5.h`
Purpose: V5 COM map, very close to V4 but with `CMN_MODE_CONTD` and a reserved tail slot. Important symbols remain SSC, PLL loop/filter, divider starts, integrator gains, VCO tune/calibration, clock select, common config/rate override, and binary VCO compare registers. Dependency/integration role: main common-block register namespace for V5 PHY bring-up. Risks/study notes: similarity to V4 masks small layout differences; `RESERVED_1` documents an occupied hole, which is useful when comparing dumps or auto-generated tables.
