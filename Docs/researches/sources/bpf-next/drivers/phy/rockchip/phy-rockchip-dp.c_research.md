# Research: sources/bpf-next/drivers/phy/rockchip/phy-rockchip-dp.c

Source group: `group-002986-e5dc94e653f9`
Grouped report: `Docs/researches/groups/group-002986-e5dc94e653f9_research.md`

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-dp.c`
- Purpose: simple RK3288 DisplayPort PHY driver that toggles PHY power and a 24 MHz clock via GRF syscon bits.
- Important symbols/config: `struct rockchip_dp_phy` contains the GRF regmap and `phy_24m` clock. `rockchip_set_phy_state()` is the core routine, writing `GRF_SOC_CON12` to control SIDDQ and enabling/disabling the clock.
- Dependencies/integration: requires parent syscon node, generic PHY, and one DT clock named `24m`. Probe also programs `GRF_EDP_REF_CLK_SEL_INTER` once to select the internal reference clock source.
- Risks/study notes: functionality is intentionally narrow: no runtime PM, no suspend hooks, no rate negotiation. GRF write failures are surfaced, but there is no rollback if clock enable succeeds and later users fail.
