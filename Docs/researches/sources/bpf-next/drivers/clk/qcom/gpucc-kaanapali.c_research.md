# Research: sources/bpf-next/drivers/clk/qcom/gpucc-kaanapali.c

Source group: `group-001155-b6b2cbabf478`
Grouped report: `Docs/researches/groups/group-001155-b6b2cbabf478_research.md`

## `sources/bpf-next/drivers/clk/qcom/gpucc-kaanapali.c`
Purpose: GPU clock-controller driver for the Qualcomm “Kaanapali” GPU block. It is structurally similar to `gpucc-glymur.c` but with a different PLL configuration, clock inventory, and timing details.

Important symbols/configuration: `gpu_cc_pll0` uses Taycan/Eko-T settings for 950 MHz, with `cal_l` present in `gpu_cc_pll0_config`. A single parent map covers TCXO, local PLL outputs, and global PLL0 sources. Main roots are `gpu_cc_gmu_clk_src` and `gpu_cc_hub_clk_src`; both set `hw_clk_ctrl = true`, unlike the Glymur file. Branches cover AHB, CX/GX GMU, hub AON/CX-int, SMMU vote, demet, DPM, and memnoc. `gpu_cc_cx_gdsc` again represents the CX domain, but its `clk_dis_wait_val` is `0x8` rather than `0xf`. Critical CBCRs differ from Glymur and include `GPU_CC_RSCC_HUB_AON_CLK`.

Dependencies: same Qualcomm clock/GDSC/reset infrastructure as the Glymur driver, plus `dt-bindings/clock/qcom,kaanapali-gpucc.h`.

Integration role: another per-GPU clock provider using the shared `qcom_cc_probe()` path; it exports GPU-local resources tailored to the Kaanapali hardware instance.

Risks: notable drift from the Glymur variant is easy to miss because the files are highly similar. `hw_clk_ctrl = true` on the RCGs changes ownership/behavior and should be considered when comparing bring-up issues across targets. As with the other driver, fractional divisors in rate tables and lack of visible GX domain definition are points to inspect further.

Study notes: compare this file directly against `gpucc-glymur.c` to isolate hardware-family deltas: PLL programming, available branch clocks, critical CBCRs, and GDSC timing.
