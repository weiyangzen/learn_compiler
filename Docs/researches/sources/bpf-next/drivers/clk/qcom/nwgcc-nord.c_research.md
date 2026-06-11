# Research: sources/bpf-next/drivers/clk/qcom/nwgcc-nord.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/nwgcc-nord.c`
Purpose: Platform clock-controller driver for the “NWGCC” block on Nord. It mainly describes a fixed PLL, two programmable GP clocks, a set of branch/vote clocks for camera/display/video/GPU paths, and reset lines.

Important symbols/configuration: `nw_gcc_gpll0` and `nw_gcc_gpll0_out_even` provide the main and even-divided PLL outputs. `nw_gcc_gp1_clk_src` and `nw_gcc_gp2_clk_src` are shared RCGs with frequency tables at 60/100/200 MHz. Most other clocks are plain `clk_branch` gates with carefully chosen halt semantics such as `BRANCH_HALT_SKIP` or `BRANCH_HALT_VOTED`. `nw_gcc_nord_critical_cbcrs[]` identifies always-on/critical CBCRs for the framework.

Dependencies/integration: Uses the standard QCOM platform path (`qcom_cc_probe`) with a simple MMIO regmap. Integrates DT clock IDs from `qcom,nord-nwgcc.h`, reset IDs, and the common clock driver data path (`qcom_cc_driver_data`) to mark critical clocks.

Risks: The file is mostly data, so correctness depends on register offsets, halt types, and enable masks being exact. Some branches use different enable and halt registers or vote registers (`0x76000` for GPU source gates), which is easy to misread when debugging enable flow.

Study notes: Compared with more complex video/serial/GDSC drivers, this is a relatively pure “clock catalog” file. The useful pattern to study is how critical CBCRs are fed into `driver_data` without requiring explicit clock objects for those always-on paths.
