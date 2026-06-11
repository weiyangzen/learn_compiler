## `sources/bpf-next/drivers/clk/qcom/gcc-sm6115.c`
Purpose: Qualcomm GCC clock controller driver for SM6115/SM4250. It declares the SoC clock tree, reset lines, and power domains, then binds them into the common QCOM clock-controller framework via `qcom_cc_map()`, `qcom_cc_register_rcg_dfs()`, and `qcom_cc_really_probe()`.

Important symbols/configuration:
- PLL roots: `gpll0`, `gpll3`, `gpll4`, `gpll6`, `gpll7`, `gpll8`, `gpll9`, `gpll10`, `gpll11`, with dedicated `alpha_pll_config` data for `gpll8/9/10/11`.
- Postdiv outputs are modeled explicitly with `clk_alpha_pll_postdiv` (`gpll0_out_aux2`, `gpll10_out_main`, `gpll11_out_main`, etc.), including read-only vs mutable ops differences.
- Parent routing is centralized in `gcc_parent_map_*` plus `gcc_parents_*`; these drive many `clk_rcg2` source clocks.
- Large `freq_tbl` sets encode allowed rates for camera, QUPV3, SDCC, UFS, USB, PDM, GP, and video domains. Several entries use fractional divisors (`1.5`, `2.5`, `3.5`, etc.), so the table contents are ABI-relevant for consumers requesting discrete rates.
- Leaf clocks are mostly `clk_branch` instances with `halt_reg`, `enable_reg`, optional HWCG bits, and parent source linkage. Critical always-on paths are marked with `CLK_IS_CRITICAL`.
- Power/reset description is bundled in `gcc_sm6115_gdscs[]` and `gcc_sm6115_resets[]`; exported clocks are indexed by DT binding IDs in `gcc_sm6115_clocks[]`.

Dependencies:
- Relies on Qualcomm common clock helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Public clock/reset numbering comes from `dt-bindings/clock/qcom,gcc-sm6115.h`.
- Probe-time programming depends on `regmap` and platform-device/of matching.

Integration role:
- This file is the hardware description layer between SM6115 GCC registers and the generic Linux clock/reset/power-domain APIs.
- Camera/video/UFS/USB/QUPV3 consumers only see stable clock IDs; this driver translates those IDs into register programming and parent/rate propagation.
- DFS is enabled only for QUPV3 serial engine RCGs through `gcc_dfs_clocks[]`.

Risks:
- Heavy use of hand-coded register offsets and parallel arrays means index/offset mismatches are easy to introduce and hard to detect.
- Many near-duplicate `clk_rcg2` and branch definitions reuse shared tables; an incorrect shared table would fan out to multiple peripherals.
- Probe only explicitly configures `gpll8/9/10/11`; behavior of other PLLs depends on boot firmware state and common framework expectations.
- Mixed `BRANCH_HALT`, `BRANCH_HALT_DELAY`, `BRANCH_HALT_SKIP`, and voted variants indicate hardware-specific sequencing; changing these casually risks hangs or false-ready status.

Study notes:
- The structural pattern is: PLL/root definition -> parent maps -> RCG source clocks -> branch clocks -> clock/reset/GDSC registration arrays -> probe.
- Camera is the densest subsystem here; tracing from `*_CLK_SRC` to `*_CLK` pairs is the fastest way to understand actual consumer-visible paths.
- `gcc_sm6115_desc` is the final aggregation point worth checking first when mapping IDs to exported resources.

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
