# Research: sources/bpf-next/drivers/pinctrl/pinctrl-rockchip.c

Source group: `group-003022-98773c946d3c`
Grouped report: `Docs/researches/groups/group-003022-98773c946d3c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-rockchip.c`
- Purpose: primary Rockchip SoC pinctrl driver. It handles DT parsing, mux selection, per-SoC register addressing, pull/drive/schmitt pinconf, routing quirks, and pinctrl registration for many Rockchip families from `RK2928` through `RK3588`.
- Important symbols/configuration:
  - Bank/SoC description macros: `PIN_BANK*`, `RK_MUXROUTE_*`, `WRITE_MASK_VAL`.
  - Core helpers: `pin_to_bank()`, `bank_num_to_bank()`, `rockchip_get_mux()`, `rockchip_set_mux()`, `rockchip_set_pull()`, `rockchip_set_drive_perpin()`, `rockchip_set_schmitt()`.
  - DT parsing: `rockchip_pinctrl_child_count()`, `rockchip_pinctrl_parse_groups()`, `rockchip_pinctrl_parse_functions()`, `rockchip_pinctrl_parse_dt()`.
  - Registration/probe: `rockchip_pinctrl_register()`, `rockchip_pinctrl_get_soc_data()`, `rockchip_pinctrl_probe()`.
  - SoC-specific data model: large `*_pin_banks[]`, `*_pin_ctrl`, `*_mux_recalced_data[]`, and `*_mux_route_data[]` tables.
- Dependencies/integration:
  - Depends on `pinctrl-rockchip.h` for all internal types.
  - Integrates with DT via `rockchip,pins`, child function/group nodes, optional `rockchip,grf`, `rockchip,pmu`, and `rockchip,ioc1` syscon phandles.
  - Uses regmap heavily; register access may go to GRF, PMU, separate pull regmaps, or IOC1 depending on SoC and bank.
  - Populates child GPIO bank platform devices via `of_platform_populate()`.
- Integration role:
  - Central pinctrl implementation shared by many Rockchip SoCs.
  - Encodes SoC differences mostly as data tables plus per-SoC `pull_calc_reg`, `drv_calc_reg`, and `schmitt_calc_reg` callbacks.
  - Converts DT pin groups/functions into generic kernel pinctrl structures, then defers actual GPIO-level I/O to child bank drivers.
- Risks / caveats visible here:
  - Very high special-case density: `RV1103B`, `RV1126`, `RK3506`, `RK3568`, `RK3576`, `RK3588`, etc. all have bespoke offset logic. Regressions are easy when extending tables or generic helpers.
  - `rockchip_pmx_set()` reverts already-programmed pins to mux `0` on partial failure, not to the original mux. Recovery is lossy.
  - `rockchip_pinconf_set()` checks `rockchip_set_mux(...) != RK_FUNC_GPIO`; since success is `0`, this only works if `RK_FUNC_GPIO` is also `0`.
  - Several calc helpers only `dev_err()` on unsupported bank/pin combinations and still continue unless they explicitly return an error; callers must rely on each helper’s exact behavior.
  - DT parsing assumes the `rockchip,pins` property is strictly `<bank pin mux phandle>` quads; malformed or stale bindings fail hard.
- Study notes:
  - The file’s architecture is “generic engine + giant SoC tables”.
  - Mux handling is the densest logic: width can be 2/3/4 bits, source may be PMU/GRF split, and some pins require “recalced” locations or extra route register writes.
  - Pull/drive/schmitt support appears incrementally by SoC generation; older SoCs often lack drive/schmitt callbacks entirely.
  - Suspend/resume has an RK3288-only fixup for `GPIO6_C6` because Maskrom can disturb mux state across resume.
