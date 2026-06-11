# Research: sources/bpf-next/drivers/net/ethernet/arc/emac_rockchip.c

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/arc/emac_rockchip.c`
- Purpose: Rockchip-specific glue layer around the generic ARC EMAC driver.
- Important symbols: `struct emac_rockchip_soc_data` carries GRF offsets and clock quirks; `emac_rockchip_set_mac_speed()` rewrites GRF speed bits; DT match table selects RK3036/RK3066/RK3188 settings.
- Dependencies: syscon/regmap for GRF access, common clock framework, optional PHY regulator, DT `phy-mode`, and generic `arc_emac_probe()`/`arc_emac_remove()`.
- Integration role: allocates the netdev/private wrapper, validates RMII-only operation, enables clocks/regulator, programs GRF mode/speed, then hands control to the shared ARC EMAC core.
- Risks/study notes: initial setup hardcodes RMII + 100M before PHY negotiation; only 10/100 are supported in the Rockchip speed callback; unwind paths are nontrivial because `refclk`, optional `macclk`, and optional regulator all have separate teardown requirements.
