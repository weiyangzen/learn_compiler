# Research: sources/bpf-next/drivers/clk/meson/meson-aoclk.c

Source group: `group-001114-8b3538680445`
Grouped report: `Docs/researches/groups/group-001114-8b3538680445_research.md`

## `sources/bpf-next/drivers/clk/meson/meson-aoclk.c`
Purpose: shared AO clock-controller probe helper plus AO reset-controller registration.

Important symbols/configuration: `meson_aoclk_do_reset()` issues a write-one reset pulse using `data->reset_reg` and the per-reset bit table; `meson_aoclk_reset_ops` exposes only `.reset`; `meson_aoclkc_probe()` first delegates clock registration to `meson_clkc_syscon_probe()`, then reconstructs the containing `meson_aoclk_data` from match data and registers a `reset_controller_dev`.

Dependencies: `meson-aoclk.h` structures, `meson-clkc-utils` registration path, `syscon_node_to_regmap()` for the parent node, Linux reset-controller framework.

Integration role: AO SoC files such as `gxbb-aoclk.c` provide only data tables and set `.probe = meson_aoclkc_probe`.

Risks: `container_of(clkc_data, struct meson_aoclk_data, clkc_data)` depends on the embedded-layout contract from `meson-aoclk.h`; reset writes are fire-and-forget with no readback or bounds check beyond `nr_resets`; probe assumes the parent DT node owns the regmap.

Study notes: this file is the control-plane glue for AO drivers. The clock tree itself lives in SoC files; this file adds reset support on top of the generic Meson clock registration flow.
