# Research: sources/bpf-next/drivers/clk/qcom/dispcc-eliza.c

Source group: `group-001125-8b5e0e8fc3f3`
Grouped report: `Docs/researches/groups/group-001125-8b5e0e8fc3f3_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-eliza.c`
Purpose: display clock controller driver for the Eliza platform. It defines PLLs, root clock generators, dividers, branches, resets, and power domains for the display subsystem, then hands registration to the common Qualcomm CC probe path.

Important symbols/configuration:
- DT parent indices enumerate required external inputs such as `BI_TCXO`, `BI_TCXO_AO`, `SLEEP_CLK`, DSI PHY outputs, DP PHY link/VCO clocks, and HDMI PHY PLL clock.
- Three PLLs are defined: `disp_cc_pll0`, `disp_cc_pll1` (Lucid OLE, TCXO parent), and `disp_cc_pll2` (Pongo ELU, sleep-clock parent). Their `alpha_pll_config` blocks are visible hardware programming payloads.
- Many `parent_map` / `clk_parent_data` tables describe mux encoding for different display clock families.
- RCGs cover byte, pixel, DP link/pixel, HDMI, MDP, VSYNC, OSC, sleep, and XO roots; branches expose consumer-facing gates; `clk_regmap_div` instances create interface/link-divider leaves.
- Two GDSCs (`mdss_gdsc`, `mdss_int2_gdsc`), three resets, and critical CBCR registers are bundled into `disp_cc_eliza_desc`.
- `clk_eliza_regs_configure()` sets `BIT(4)` in `DISP_CC_MISC_CMD` to enable MDP clock gating.

Dependencies/integration:
- Depends on `common.h` probe helpers, alpha PLL/RCG/branch/divider implementations, reset/GDSC infrastructure, and DT binding `qcom,eliza-dispcc.h`.
- Sets `.use_rpm = true`, so common probe will runtime-resume the device during registration.
- The large `disp_cc_eliza_clocks[]` array is the DT ABI mapping from binding IDs to actual clocks.

Risks:
- The visible MDP frequency table repeats the same parent/divider tuple for many distinct output rates; correctness depends on downstream clock ops or hidden PLL programming assumptions not shown here.
- Several parents are represented by the same PLL hw with different symbolic names (`OUT_MAIN`, `OUT_EVEN`), so mux semantics rely on parent-map encoding rather than distinct hw objects.
- Register coverage comment notes some addresses beyond `max_register` belong to TrustZone; accidental expansion could cross secure boundaries.

Study notes:
- This file is mostly declarative hardware topology plus one tiny register quirk hook.
- Read it together with `common.c`: the SoC file defines topology/data; the common layer performs nearly all registration and power-management plumbing.
