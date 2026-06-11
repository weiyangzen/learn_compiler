# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/display/dsi_phy_14nm.xml

Source group: `group-001726-4b443f416ae7`
Grouped report: `Docs/researches/groups/group-001726-4b443f416ae7_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/display/dsi_phy_14nm.xml`
- Purpose: 14nm DSI PHY register description with separate common, per-lane, and PLL domains.
- Important symbols: `DSI_14nm_PHY_CMN` exposes a few meaningful bitfields like `CLK_CFG0/1`, `GLBL_TEST_CTRL`, `PLL_CNTRL`, and `LDO_CNTRL`; `DSI_14nm_PHY` provides a 5-lane array with explicit HS/TA timing fields; `DSI_14nm_PHY_PLL` is a broad PLL tuning/status map.
- Dependencies/config: standalone register metadata; notable configuration split between common control and lane-local timing/strength registers.
- Integration role: low-level PHY timing and clock synthesis backend for 14nm DSI hardware, paired with the generic DSI host controller map.
- Risks: most PLL registers are unlabeled beyond names, so misuse risk remains high despite the map. `CLK_CFG0` defines both `DIV_CTRL_3_0` and `DIV_CTRL_7_4` on the same bit range, which looks suspicious or incomplete.
- Study notes: focus on the explicit timing bitfields in `LN[*].TIMING_CTRL_*` and the few power/PLL enable bits before diving into the large unnamed PLL register bank.
