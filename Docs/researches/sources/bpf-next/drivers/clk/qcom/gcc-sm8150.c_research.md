# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm8150.c

Source group: `group-001151-b7fedf31e2d9`
Grouped report: `Docs/researches/groups/group-001151-b7fedf31e2d9_research.md`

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
