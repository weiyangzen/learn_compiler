# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/display/dsi_phy_28nm_8960.xml

Source group: `group-001726-4b443f416ae7`
Grouped report: `Docs/researches/groups/group-001726-4b443f416ae7_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/display/dsi_phy_28nm_8960.xml`
- Purpose: variant register map for the 28nm/8960-era DSI PHY, with separate PHY, misc/calibration, and PLL blocks.
- Important symbols: `DSI_28nm_8960_PHY` is a reduced older layout; `DSI_28nm_8960_PHY_MISC` contains regulator plus calibration trigger/status registers; `DSI_28nm_8960_PHY_PLL` is a compact PLL block with `CTRL_*` registers and `RDY.PLL_RDY`.
- Dependencies/config: differs materially from generic `dsi_phy_28nm.xml`, so this is not just a naming alias; it has fewer per-lane registers and a distinct misc/calibration domain.
- Integration role: special-case support for older MSM8960-class hardware where PHY calibration and PLL control are partitioned differently.
- Risks: semantics are especially thin here; most registers are opaque numbered controls. Driver code must know exact programming sequences from elsewhere.
- Study notes: treat this as a legacy branch of the DSI PHY family, not as a drop-in subset of the later 28nm map.
