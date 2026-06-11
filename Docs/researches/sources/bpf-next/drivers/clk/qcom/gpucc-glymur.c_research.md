# Research: sources/bpf-next/drivers/clk/qcom/gpucc-glymur.c

Source group: `group-001155-b6b2cbabf478`
Grouped report: `Docs/researches/groups/group-001155-b6b2cbabf478_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-glymur.c`
Purpose: GPU clock-controller driver for the Qualcomm “Glymur” GPU block. It defines GPU PLLs, root generators, branch clocks, one GDSC, resets, and critical always-on CBCRs.

Important symbols/configuration: `gpu_cc_pll0` is a Taycan/Eko-T alpha PLL configured for 1150 MHz by `gpu_cc_pll0_config`; `gpu_cc_pll0_out_even` exposes a post-divided output. Parent maps allow switching between TCXO, global PLL0 inputs, and local GPU PLL outputs. `gpu_cc_ff_clk_src`, `gpu_cc_gmu_clk_src`, and `gpu_cc_hub_clk_src` are the main RCGs; `gpu_cc_hub_div_clk_src` feeds hub/AHB branches. Branch clocks cover GMU, hub, GX/CX support clocks, SMMU vote, sleep, and debug/measurement paths. `gpu_cc_cx_gdsc` models the CX power domain with `POLL_CFG_GDSCR | RETAIN_FF_ENABLE`. `gpu_cc_glymur_driver_data` lists the alpha PLL and critical CBCRs that should stay enabled. Probe is trivial: `qcom_cc_probe()` with the descriptor.

Dependencies: common Qualcomm clock support (`common.h`, PLL/RCG/branch helpers), GDSC framework, reset framework, regmap, and `dt-bindings/clock/qcom,glymur-gpucc.h`.

Integration role: a narrow per-IP provider for GPU clocks/resets/power on a larger SoC. Compared with GCC, it manages only the GPU-local clock tree and relies on parent clocks supplied externally through DT indices.

Risks: `gpu_cc_parent_data_1` maps both `P_GPU_CC_PLL0_OUT_MAIN` and `P_GPU_CC_PLL0_OUT_ODD` to `&gpu_cc_pll0.clkr.hw`, so “odd” is not independently modeled in this excerpt. Frequency tables again use fractional divisors like `1.5`, which need correct macro semantics elsewhere. Only the CX GDSC is described; GX handling is outside this file.

Study notes: this is a compact example of Qualcomm CC structure: local PLL -> RCGs -> branches -> exported arrays -> `qcom_cc_desc` -> `qcom_cc_probe()`.
