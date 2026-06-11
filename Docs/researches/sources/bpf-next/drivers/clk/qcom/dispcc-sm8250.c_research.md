# Research: sources/bpf-next/drivers/clk/qcom/dispcc-sm8250.c

Source group: `group-001127-de4f144b5e32`
Grouped report: `Docs/researches/groups/group-001127-de4f144b5e32_research.md`

## `sources/bpf-next/drivers/clk/qcom/dispcc-sm8250.c`
- Purpose: shared high-end display clock driver for `sc8180x`, `sm8150`, `sm8250`, and `sm8350`, with two PLLs, multiple DP/eDP/DPTX pipelines, dual DSI paths, one GDSC, runtime-PM-managed probe, and per-variant clock topology tweaks.
- Important symbols/configuration: `disp_cc_pll0`/`disp_cc_pll1` start as Lucid PLLs; probe rewrites PLL configs/ops for `sc8180x`/`sm8150` (Trion-compatible path) and for `sm8350` (Lucid 5LPE path plus register-offset shifts); clock arrays include removable divider clocks and eDP GTC clocks that are nulled out for some compatibles.
- Dependencies: depends on `pm_runtime`, `of_device_is_compatible`, multiple PLL configurators (`clk_lucid_pll_configure`, `clk_lucid_5lpe_pll_configure`), and many external PHY parents for DP, DPTX, eDP, and DSI.
- Integration role: one driver instance serves several SoC families by mutating shared static clock definitions before calling `qcom_cc_really_probe`; it also enforces runtime-power sequencing around register access.
- Risks and study notes: the probe function mutates global static structures (`disp_cc_pll*_config`, `disp_cc_pll*_init`, `cmd_rcgr` offsets, divider widths, and the exported clock array), so correctness depends on single-driver-instance assumptions and careful deferred-probe idempotence; the `sm8350` path’s `offset_applied` guard prevents repeated offset subtraction but also makes the mutation process-global; divider clock exports are removed entirely for some compatibles, so ABI-visible clock availability changes by compatible string.
