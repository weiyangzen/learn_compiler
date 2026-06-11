# Research: sources/bpf-next/drivers/clk/rockchip/clk-rk3588.c

Source group: `group-001169-760bb3e7779c`
Grouped report: `Docs/researches/groups/group-001169-760bb3e7779c_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-rk3588.c`

- Purpose: RK3588 CRU driver defining the SoC clock tree, PLLs, CPU cluster clocks, peripheral/root clocks, reset/restart hookup, and a split early/late registration path.
- Important symbols/configuration: `rk3588_pll_rates` enumerates supported PLL outputs; `rk3588_cpub0clk_rates`, `rk3588_cpub1clk_rates`, and `rk3588_cpulclk_rates` describe safe CPU/DSU reparenting during rate changes via `pre_muxs`/`post_muxs`; `rk3588_cpub0clk_data`, `rk3588_cpub1clk_data`, `rk3588_cpulclk_data` encode per-cluster register layout; large `PNAME(...)` tables define mux parent sets; `rk3588_early_clk_branches` contains most static topology, while `rk3588_clk_branches` adds late `GATE_LINK` dependencies.
- Dependencies: Linux common clock framework headers, DT IDs from `dt-bindings/clock/rockchip,rk3588-cru.h`, and Rockchip helpers/macros from `clk.h` such as `PLL`, `COMPOSITE`, `COMPOSITE_FRACMUX`, `GATE_LINK`, `rockchip_clk_register_armclk`, `rockchip_clk_finalize`, `rk3588_rst_init`.
- Integration role: `rk3588_clk_early_init()` is bound via `CLK_OF_DECLARE_DRIVER` for pre-driver bring-up, maps CRU registers, registers PLLs/ARM clocks/early branches, and installs the OF clock provider. `clk_rk3588_probe()` later registers late branches, finalizes the provider, initializes resets, installs restart notification, and re-adds the clock provider so defaults/reparenting apply to newly exposed clocks.
- Risks: this file is mostly declarative register programming; correctness depends on exact register offsets, bit shifts, mux parent ordering, and clock IDs. The early/late split adds ordering sensitivity: consumers available before probe only see the early subset, and late `GATE_LINK` clocks rely on `early_ctx` surviving until platform probe.
- Study notes: the CPU-rate macros are the core design point here; they explicitly switch clusters to alternate parents/dividers before and after PLL changes. The file also shows how Rockchip models complex audio/display clocks with fracmuxes and how “critical” roots are kept ungated across subsystems.
