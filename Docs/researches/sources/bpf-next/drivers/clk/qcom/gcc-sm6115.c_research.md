# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm6115.c

Source group: `group-001149-3d6042c4f4b3`
Grouped report: `Docs/researches/groups/group-001149-3d6042c4f4b3_research.md`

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
