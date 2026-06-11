# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/display/dsi_phy_20nm.xml

Source group: `group-001726-4b443f416ae7`
Grouped report: `Docs/researches/groups/group-001726-4b443f416ae7_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/display/dsi_phy_20nm.xml`
- Purpose: 20nm DSI PHY and regulator register map.
- Important symbols: `DSI_20nm_PHY` has four data-lane arrays plus separate `LNCK_*` clock-lane registers, explicit `TIMING_CTRL_0..11` bitfields, global control/strength/BIST registers, and `GLBL_TEST_CTRL`; `DSI_20nm_PHY_REGULATOR` models external regulator control.
- Dependencies/config: the split between `LN[]` and dedicated `LNCK_*` differs from 7/10/14nm files that use a 5-lane array; this matters for generator output and driver indexing.
- Integration role: describes older D-PHY hardware where clock lane is addressed separately and regulator programming is a distinct MMIO block.
- Risks: many control and BIST registers have names only; there is enough structure to generate offsets, but not enough semantics to validate values. Reusing helpers across process nodes will be error-prone because lane modeling differs.
- Study notes: compare this with `dsi_phy_28nm.xml`; the structure is very similar and likely represents a family of older PHY generations.
