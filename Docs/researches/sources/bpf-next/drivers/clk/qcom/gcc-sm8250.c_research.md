# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm8250.c

Source group: `group-001151-b7fedf31e2d9`
Grouped report: `Docs/researches/groups/group-001151-b7fedf31e2d9_research.md`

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
