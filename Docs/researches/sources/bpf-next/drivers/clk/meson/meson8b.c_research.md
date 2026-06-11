# Research: sources/bpf-next/drivers/clk/meson/meson8b.c

Source group: `group-001114-8b3538680445`
Grouped report: `Docs/researches/groups/group-001114-8b3538680445_research.md`

## `sources/bpf-next/drivers/clk/meson/meson8b.c`
Purpose: large legacy-style clock controller for Meson8, Meson8b, and Meson8m2. It defines full SoC clock trees, reset lines, and CPU clock transition handling, using early `CLK_OF_DECLARE_DRIVER` registration rather than a platform driver.

Important symbols/configuration: extensive `HHI_*` register offsets; root PLLs (`fixed`, `sys`, HDMI/video, and Meson8m2-only GP PLL); shared distribution clocks (`fclk_div*`, `mpll*`, `clk81`); CPU clock path (`cpu_in_sel`, `cpu_scale_div`, `cpu_scale_out_sel`, `cpu_clk`) plus notifier `meson8b_cpu_clk_notifier_cb()` that temporarily switches the CPU clock parent during rate changes; display/video trees; Mali/VPU/VDEC composites; large gate sets via `MESON8B_PCLK`; per-SoC exported tables `meson8_hw_clks`, `meson8b_hw_clks`, `meson8m2_hw_clks`; reset metadata `meson8b_clk_reset_bits`.

Dependencies: `clk-regmap`, `clk-pll`, `clk-mpll`, `meson-clkc-utils.h`, DT binding headers for clocks and resets, syscon/regmap, reset-controller core.

Integration role: `meson8b_clkc_init_common()` gets the parent HHI regmap, registers a reset controller, registers all clocks with `of_clk_hw_register()`, installs the CPU notifier, and publishes the OF clock provider. Three `CLK_OF_DECLARE_DRIVER` entries select the correct clock table by compatible string.

Risks: several comments document unknown or skipped parents, so rate calculations rely on partial hardware knowledge; CPU rate changes depend on a notifier workaround and `udelay(100)`, not a coordinated clock-rate framework; many gates remain `CLK_IGNORE_UNUSED`; sparse per-SoC tables plus shared symbol names increase the chance of mismatched topology if edited carelessly; reset semantics include active-low lines, handled manually in `meson8b_clk_reset_update()`.

Study notes: this file mixes three concerns: clock topology, reset control, and CPU-transition sequencing. The clearest reading order is roots/distribution, CPU path, media/audio/video trees, gate inventories, exported clock tables, then reset/notifier init logic.
