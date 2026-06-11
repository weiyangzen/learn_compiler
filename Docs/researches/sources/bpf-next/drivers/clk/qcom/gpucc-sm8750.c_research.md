# Research: sources/bpf-next/drivers/clk/qcom/gpucc-sm8750.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-sm8750.c`
- Purpose: SM8750 GPUCC driver for a newer GPU clock block with one Taycan ELU PLL, one post-divider output, clock branches, resets, and a single CX GDSC.
- Important symbols: `gpu_cc_pll0` stores its config inline via `.config = &gpu_cc_pll0_config`; `gpu_cc_pll0_out_even` exposes a divided PLL output used by `gpu_cc_gmu_clk_src`; `gpu_cc_sm8750_driver_data` marks critical CBCR registers that must stay enabled.
- Dependencies: same QCOM clock framework pieces as other GPUCC drivers, plus runtime/RPM-aware probe path through `qcom_cc_probe()` and `use_rpm = true`.
- Integration role: `gpu_cc_sm8750_desc` supplies clocks, resets, GDSCs, RPM usage, and driver data so the common probe can configure PLLs and force-enable critical CBCRs without a custom per-clock probe sequence.
- Risks: only a subset of clocks is modeled compared with older GPUCC blocks; several always-on clocks are represented only as raw CBCR addresses in `gpu_cc_sm8750_critical_cbcrs[]`, so missing/incorrect addresses would silently break power management rather than DT-visible clock registration.
- Study notes: notable deltas from SM8650 are the simpler power-domain model, postdiv exposure as a registered clock, and use of common-driver data instead of manual `qcom_branch_set_clk_en()` calls in probe.
