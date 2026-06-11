# Research: sources/bpf-next/drivers/phy/rockchip/phy-rockchip-usbdp.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-usbdp.c`
- Purpose: Rockchip Samsung-IP combo PHY driver for USB3 + DisplayPort over dedicated wiring or Type-C alternate mode, targeting RK3576/RK3588 class hardware.
- Important symbols: `struct rk_udphy`, `struct rk_udphy_cfg`, `rk_udphy_init()`, `rk_udphy_power_on()/off()`, `rk_udphy_dp_phy_configure()`, Type-C callbacks `rk_udphy_orien_sw_set()` and `rk_udphy_typec_mux_set()`.
- Configuration/register model: large PMA/GRF programming model with hard-coded init/refclk sequences, lane mux tables, per-link-rate DP TX drive tables, and GRF write-mask encoding via `RK_UDPHY_GEN_GRF_REG`.
- Dependencies: generic PHY, regmap/syscon, bulk clock/reset APIs, GPIO descriptors for SBU steering, Type-C switch/mux APIs, USB/DP configure opts.
- Integration role: exposes two logical PHYs (`PHY_TYPE_USB3`, `PHY_TYPE_DP`) from one hardware block, arbitrates shared resets/clocks, and adapts routing based on DT lane mux or live Type-C state.
- Risks: state machine is subtle (`mode`, `status`, `mode_change`, `dp_in_use`, `flip`) and easy to regress; unsupported requested modes only log and return success; `rk_udphy_status_check()` defers probe on LCPLL lock failure as a workaround, indicating unresolved bring-up fragility.
- Study notes: DT can fully pin lane mapping via `rockchip,dp-lane-mux`, otherwise Type-C policy drives defaults; `maximum-speed` can force HS-only behavior by disabling USB3 port use.
