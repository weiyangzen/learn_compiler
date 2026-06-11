# Research: sources/bpf-next/drivers/clk/meson/gxbb.c

Source group: `group-001114-8b3538680445`
Grouped report: `Docs/researches/groups/group-001114-8b3538680445_research.md`

## `sources/bpf-next/drivers/clk/meson/gxbb.c`
Purpose: main GXBB/GXL clock controller implementation. It describes PLLs, fixed-factor fanout clocks, mux/div/gate composites for audio/video/GPU/storage/decoder blocks, EE/AO gate clocks, and the per-SoC exported clock index tables.

Important symbols/configuration: large register map (`HHI_*` offsets); root PLLs (`gxbb_fixed_pll*`, `gxbb_sys_pll*`, `gxbb_gp0_pll*`, HDMI PLL variants for GXBB vs GXL); fixed fanout clocks (`fclk_div{2,3,4,5,7}`); major functional trees for `clk81`, SAR ADC, Mali, audio master clocks, 32 kHz clock, SD/eMMC/NAND, VPU/VAPB, video pixel clocks, HDMI, VDEC, and generic clock output. `gxbb_hw_clks` and `gxl_hw_clks` are the exported ABI tables keyed by dt-binding IDs. Match data selects `gxbb_clkc_data` vs `gxl_clkc_data`.

Dependencies: common Meson clock primitives (`clk-regmap`, `clk-pll`, `clk-mpll`, `vid-pll-div`), generic registration helpers in `meson-clkc-utils.h`, and `dt-bindings/clock/gxbb-clkc.h`.

Integration role: provides the SoC-specific topology for `meson_clkc_syscon_probe`; platform binding is via `"amlogic,gxbb-clkc"` and `"amlogic,gxl-clkc"`.

Risks: many parent selections are only partially documented and encoded via sparse value tables; several clocks rely on global name fallback (`.name = "...", .index = -1`) to bridge GXBB/GXL variant differences, so renaming breaks linkage silently; `CLK_GET_RATE_NOCACHE` is used where display firmware or other blocks may touch the same registers; many gates are still marked `CLK_IGNORE_UNUSED`; some clocks are marked critical due to missing clock handoff in firmware/CCF rather than intrinsic hardware need.

Study notes: read this as a layered graph. First identify root PLLs, then shared distribution clocks (`fclk_div*`, `mpll*`, `clk81`), then per-subsystem composites. The two exported `*_hw_clks` arrays are the final “public surface” of the file.
