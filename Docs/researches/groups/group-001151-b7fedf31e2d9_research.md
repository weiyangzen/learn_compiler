## `sources/bpf-next/drivers/clk/qcom/gcc-sm8150.c`

Purpose: Qualcomm GCC driver for the SM8150 SoC. It models the global clock controller as Linux CCF objects, plus reset lines and GDSC power domains, then binds them to `compatible = "qcom,gcc-sm8150"` through a platform driver.

Important symbols/configuration:
- Root clocks are `gpll0`, `gpll7`, `gpll9`, plus `gpll0_out_even` post-divider. Parent selection is normalized through `gcc_parent_map_*` and `gcc_parents_*`.
- Most programmable sources are `struct clk_rcg2` instances with explicit `freq_tbl` tables; common patterns are reuse across similar blocks (`gp1/2/3`, many QUPv3 serial engines, PCIe/UFS/USB aux and master clocks).
- Leaf gates are `struct clk_branch` objects with careful halt semantics: `BRANCH_HALT`, `BRANCH_HALT_VOTED`, `BRANCH_HALT_DELAY`, and `BRANCH_HALT_SKIP` for external or non-pollable clocks.
- `gcc_sm8150_clocks[]`, `gcc_sm8150_resets[]`, and `gcc_sm8150_gdscs[]` are the ABI-facing registration tables keyed by the DT binding enums from `qcom,gcc-sm8150.h`.
- `gcc_dfs_clocks[]` registers DFS support for all visible QUPv3 serial source RCGs.
- `gcc_sm8150_probe()` maps the regmap, disables GPLL0 active input to NPU/GPU via raw `regmap_update_bits()`, registers DFS, then calls `qcom_cc_really_probe()`.

Dependencies/integration role:
- Depends on the Qualcomm clock framework helpers in `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `reset.h`, and `gdsc.h`, plus Linux CCF/regmap/platform-driver infrastructure.
- Integrates multiple subsystems behind GCC: PCIe, USB3, UFS, SDCC, QUPv3, EMAC, GPU, NPU, camera/display/video, and exposes their gates/sources/resets/power domains to consumers via DT IDs.

Risks:
- This file is highly table-driven and repetitive; enum/index drift between `dt-bindings` IDs and `gcc_sm8150_clocks[]` would silently misregister clocks.
- Shared registers with paired `_hw_ctl_clk` branches require correct bit ownership; several branches share the same halt/hwcg register but use different enable bits.
- Fractional `F(...)` entries such as `2.5` and `4.5` encode non-integer divisors through macros; mistakes here can be subtle and hardware-specific.
- `BRANCH_HALT_DELAY` and `BRANCH_HALT_SKIP` are correctness-sensitive: changing them without hardware knowledge can cause false timeout handling or unsafe polling of external clocks.
- Several clocks are marked `CLK_IS_CRITICAL`; boot/runtime stability depends on those annotations remaining accurate.

Study notes:
- Best reading order is PLLs -> parent maps -> `freq_tbl`/RCG sources -> branch gates -> registration arrays -> `probe()`.
- The QUPv3 blocks are a good template for this driver style: one reusable source table, per-port RCG instances, then per-port branch gates, then DFS registration.
- Compare raw addresses in branches/resets/GDSCs to see how GCC groups functionality by subsystem address windows.

## `sources/bpf-next/drivers/clk/qcom/gcc-sm8250.c`

Purpose: Qualcomm GCC driver for SM8250, same overall role as SM8150 but with a newer clock topology. It registers GCC clocks, reset controls, and GDSCs for `compatible = "qcom,gcc-sm8250"`.

Important symbols/configuration:
- Root clocks are `gpll0`, `gpll4`, `gpll9`, with `gpll0_out_even` as a post-divider; this file uses Lucid PLL ops instead of Trion.
- Parent sets are split into `gcc_parent_data_*`, including `_ao` variants using `bi_tcxo_ao` for always-on style sources.
- New visible clock-shaping pieces are `clk_regmap_div` read-only dividers: `gcc_cpuss_ahb_postdiv_clk_src`, `gcc_usb30_prim_mock_utmi_postdiv_clk_src`, and `gcc_usb30_sec_mock_utmi_postdiv_clk_src`.
- Compared with SM8150, topology adds PCIe controller 2, `gpll4` as an SDCC parent option, more PCIe-related reset lines, and four votable MMNOC MMU TBU GDSCs.
- `gcc_sm8250_clocks[]`, `gcc_sm8250_resets[]`, `gcc_sm8250_gdscs[]`, and `gcc_dfs_clocks[]` are the registration backbone; DFS again covers the QUPv3 serial source clocks.
- `gcc_sm8250_probe()` performs the same GPLL0 MISC-register disables for NPU/GPU, but also force-enables several clocks with raw `qcom_branch_set_clk_en()` writes before DFS registration and final probe.

Dependencies/integration role:
- Same Linux CCF/regmap/platform-driver stack as SM8150, plus `clk-regmap-divider.h` for hardware-programmed post-dividers.
- Acts as the SoC-wide clock/reset/power-domain provider for CPU AHB, PCIe0/1/2, USB3 primary/secondary, UFS card/phy, QUPv3, SDCC, GPU/NPU, TSIF, PDM, and selected display/camera/video-facing clocks.

Risks:
- Probe-time hardcoded `qcom_branch_set_clk_en()` calls are less self-describing than normal `clk_branch` objects; register drift or refactoring can desynchronize them from the rest of the model.
- Read-only divider clocks mean consumers inherit hardware state; if boot firmware programs unexpected divisors, Linux can only observe, not fix, those nodes here.
- As in SM8150, the long registration arrays must stay exactly aligned with DT binding enums.
- Multiple halt policies are mixed (`VOTED`, `DELAY`, `SKIP`); changing one without checking the hardware dependency behind it risks broken polling or false gate status.
- Reused `freq_tbl` blocks across many QUPv3 and PCIe/UFS/USB instances reduce duplication but also amplify any single table error.

Study notes:
- Differences from SM8150 are the main learning value: Lucid PLLs, read-only post-dividers, explicit always-on parent data, PCIe2 support, and more power-domain voting objects.
- Follow the CPU path specifically: `gcc_cpuss_ahb_clk_src` -> `gcc_cpuss_ahb_postdiv_clk_src` -> `gcc_cpuss_ahb_clk`; it is the clearest example of layered source construction in this file.
- The direct probe writes suggest some essential clocks are intentionally kept on outside normal consumer voting; that is an important integration distinction from purely declarative clock registration.
