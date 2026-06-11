# Research: sources/bpf-next/drivers/clk/rockchip/clk.c

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk.c`
Purpose: generic Rockchip clock-registration library used by SoC-specific clock drivers.

- Important symbols: `rockchip_clk_register_branch()` builds mux/div/gate composites; `rockchip_clk_register_frac_branch()` handles fractional dividers plus optional child muxes and notifiers; `rockchip_clk_init[_early]()` allocates provider state; `rockchip_clk_register_branches()` is the main dispatcher over `enum rockchip_clk_branch_type`; `rockchip_register_restart_notifier()` wires global restart handling.
- Dependencies: common clock framework, syscon/regmap for GRF-backed clocks, platform-device core for late linked gates, and external helpers declared in `clk.h` such as PLL/MMC/DDR/inverter/halfdiv registration.
- Integration role: all Rockchip per-SoC files describe clocks in table form and hand them to this file. It is the main translation layer from Rockchip’s table DSL into registered `struct clk` objects.
- Risks: restart state is stored in file-global statics (`rst_base`, `reg_restart`, `cb_restart`), so it is not naturally multi-instance safe. `rockchip_clk_register_factor_branch()` treats `gate_offset == 0` as “no gate”, which makes register offset 0 unusable for gated factor clocks. `rockchip_clk_register_branches()` silently continues on bad entries after logging.
- Study notes: fractional clocks are special because rate changes temporarily remux through the fractional parent via a notifier; this is one of the few places with runtime coordination logic rather than static registration.
