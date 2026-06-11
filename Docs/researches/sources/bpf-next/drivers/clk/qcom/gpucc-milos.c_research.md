# Research: sources/bpf-next/drivers/clk/qcom/gpucc-milos.c

Source group: `group-001156-a93fc31aba79`
Grouped report: `Docs/researches/groups/group-001156-a93fc31aba79_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-milos.c`
- Purpose: GPU clock controller driver for `qcom,milos-gpucc`; registers clocks, one CX power domain, resets, and critical always-on CBCRs via the common Qualcomm CC framework.
- Important symbols/config: `gpu_cc_pll0` uses a LUCID_OLE alpha PLL with an explicit 700 MHz config and exported `gpu_cc_pll0_out_even` post-divider; `gpu_cc_ff_clk_src`, `gpu_cc_gmu_clk_src`, and `gpu_cc_hub_clk_src` define the main programmable sources; `gpu_cc_milos_driver_data` adds `alpha_plls` and `clk_cbcrs`.
- Dependencies: relies on `dt-bindings/clock/qcom,milos-gpucc.h`, Qualcomm clock primitives (`clk-alpha-pll`, `clk-branch`, `clk-rcg`, divider helpers), `gdsc`, `reset`, and `common.h`/`qcom_cc_probe`.
- Integration role: `gpu_cc_milos_desc` is the exported topology for DT consumers; `use_rpm = true` and the `GPU_CC_CX_GDSC` definition show this block participates in RPM-mediated power/clock control.
- Risks/study notes: clock ID ordering is explicitly tied to DT binding order; several critical clocks are not modelled as regular `clk_regmap` entries and are only preserved through raw CBCR addresses, so ABI/review work should track both `clks[]` and `critical_cbcrs[]`.
