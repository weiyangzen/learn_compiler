# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm6125.c

Source group: `group-001149-3d6042c4f4b3`
Grouped report: `Docs/researches/groups/group-001149-3d6042c4f4b3_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sm6125.c`
Purpose: Qualcomm GCC clock controller driver for SM6125. Like the SM6115 file, it defines the SoC-wide clock, reset, and power-domain topology and registers it with the shared QCOM clock-controller core.

Important symbols/configuration:
- PLL modeling differs from SM6115: several outputs are represented as raw `clk_alpha_pll` roots (`gpll0_out_early`, `gpll3_out_early`, etc.) plus `clk_fixed_factor` derived outputs (`gpll0_out_aux2`, `gpll6_out_main`, `gpll8_out_main`, `gpll9_out_main`) instead of postdiv regmaps.
- Parent topology is encoded in `gcc_parent_map_*` and `gcc_parent_data_*`, covering camera, QUPV3 wrap0/wrap1, storage, USB, UFS, and voltage-sensor clocks.
- `clk_rcg2` sources are extensive for camera: CCI, CPP, CSI0-3, CSIPHY, JPEG, MCLK0-3, VFE0/1, plus generic GP, PDM, QUPV3, SDCC, UFS, USB, and VS clocks.
- `gcc_sm6125_hws[]` exports fixed-factor clocks as standalone `clk_hw` objects; `gcc_sm6125_desc` uses both `.clks` and `.clk_hws`.
- Probe has important SoC-specific side effects:
  - `regmap_update_bits(regmap, 0x80258, 0x1, 0x1)` disables GPLL0 active input to the video block.
  - Four `regmap_update_bits(..., 0x3000, 0x2000)` writes enable dual-edge mode for MCLK RCGs so MND divider mode works.
  - DFS is registered for both QUPV3 wrappers, not just wrap0.

Dependencies:
- Uses the same Qualcomm clock framework family as SM6115, but without explicit PLL configuration tables in this file.
- Clock/reset IDs come from `dt-bindings/clock/qcom,gcc-sm6125.h`.
- Depends on regmap/platform/of integration and generic clock-provider infrastructure.

Integration role:
- Acts as the binding between SM6125 GCC register layout and Linux consumer drivers.
- Extends beyond basic GCC by exposing voltage-sensor-related clocks (`gcc_vsensor_clk_src`, `gcc_vs_ctrl_clk`, `gcc_apc_vs_clk`, `gcc_vdd*`, `gcc_wcss_vs_clk`), plus a second QUPV3 wrapper and a richer camera pipeline.
- GDSCs for camera subdomains (`camss_vfe0`, `camss_vfe1`, `camss_top`, `cam_cpp`) show tighter power-domain decomposition than the SM6115 variant.

Risks:
- The file mixes `clk_regmap` clocks and separate `clk_hw` fixed-factor outputs; descriptor/index consistency matters more here than in SM6115.
- Probe-time magic register writes are undocumented beyond brief comments; wrong offsets/masks would silently break video or camera MCLK behavior.
- Many camera clocks share common source tables; rate-table mistakes can propagate across CSI/VFE/JPEG/CPP consumers.
- Some halt checks are voted or skipped, so software-visible enable/disable success does not always imply immediate hardware quiescence.

Study notes:
- Compared with SM6115, this file is more camera-centric and models more clocks as simple fixed-factor derivations instead of explicit programmable postdivs.
- Understanding `gcc_sm6125_hws[]` is important because not every exported clock is a `clk_regmap`.
- The most meaningful read order is: PLL/fixed-factor roots -> parent maps -> camera/QUPV3/UFS/USB RCGs -> branches -> descriptor/probe.
