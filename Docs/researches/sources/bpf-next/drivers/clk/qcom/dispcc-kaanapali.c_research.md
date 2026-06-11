# Research: sources/bpf-next/drivers/clk/qcom/dispcc-kaanapali.c

Source group: `group-001126-cd29d9146864`
Grouped report: `Docs/researches/groups/group-001126-cd29d9146864_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-kaanapali.c`
- Purpose: Qualcomm DISP_CC driver for the Kaanapali display clock controller; it declares the full clock tree, power domains, resets, and probe glue for `qcom,kaanapali-dispcc`.
- Important symbols/configuration: three PLLs (`disp_cc_pll0/1/2`) with two PLL families (`taycan_eko_t`, `pongo_eko_t`); many parent maps/data arrays encode DT parent ordering and mux select values for four DP PHYs plus two DSI PHYs; major RCGs cover `esync*`, `mdss_ahb`, `byte*`, `dptx[0-3]_{aux,link,pixel*}`, `esc*`, `mdp`, `pclk*`, `vsync`, and `osc`; `clk_kaanapali_regs_configure()` sets `DISP_CC_MISC_CMD` bit 4 to enable MDP clock gating.
- Dependencies/integration: depends on Qualcomm common clock framework helpers in `common.h`, PLL/branch/RCG/divider ops headers, `gdsc.h`, `reset.h`, and the DT binding IDs from `qcom,kaanapali-dispcc.h`; integration is descriptor-driven via `qcom_cc_probe()` with `use_rpm = true` and `qcom_cc_driver_data`.
- Risks: this file is table-heavy and index-sensitive; sparse parent-map values like `3/4/6` must match hardware mux encoding exactly, and the clock arrays must stay aligned with DT binding enums; multiple rates reuse the same parent/divider encoding, so rate-table intent should be cross-checked against framework semantics rather than assumed from the literal numbers alone.
- Study notes: this is a current “full-featured” DISP_CC pattern with internal PLL registration delegated through `driver_data`, explicit critical CBCR keepalive list, and two GDSCs (`core`, `core_int2`) using hardware-triggered control.
