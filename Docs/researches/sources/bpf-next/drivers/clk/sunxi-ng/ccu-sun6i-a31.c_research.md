# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun6i-a31.c

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun6i-a31.c`
- Purpose: full CCU description for Allwinner A31/A31s main clock controller, defining PLLs, bus clocks, module clocks, reset lines, and probe-time hardware fixups.
- Important symbols/configuration: many `SUNXI_CCU_*` macro-instantiated clocks; notable special cases are `pll_audio_sdm_table`, `pll_mipi_clk`, custom `ahb1_clk`, `csi*_mclk_clk`, GPU clocks with fixed predivs, `sun6i_a31_hw_clks`, `sun6i_a31_ccu_resets`, and `sun6i_a31_cpu_nb`.
- Dependencies: Linux common clock framework plus sunxi-ng helpers from `ccu_common.h`, `ccu_reset.h`, `ccu_div.h`, `ccu_gate.h`, `ccu_mp.h`, `ccu_mux.h`, `ccu_nm.h`, `ccu_nkm.h`, `ccu_phase.h`, `ccu_sdm.h`; clock/reset IDs come from `ccu-sun6i-a31.h`.
- Integration role: registers all clocks/resets through `devm_sunxi_ccu_probe()`, exposes DT-compatible `allwinner,sun6i-a31-ccu`, and uses a mux notifier so CPU clock is temporarily switched to the 24 MHz oscillator during PLL changes.
- Risks: probe forcibly rewrites PLL Audio divider, PLL MIPI mode, and AHB1 source/divider; comments explicitly note unsupported HDMI-mode MIPI behavior and unsupported EMAC module clock; several fixed-factor audio aliases do not match intuitive names because the 1x divider is hardwired.
- Study notes: the file is mostly declarative data for register layout; the real behavior hinges on parent lists, mux tables, divider tables, and the `clk_hw_onecell_data`/reset map inventories that define the exported ABI.
