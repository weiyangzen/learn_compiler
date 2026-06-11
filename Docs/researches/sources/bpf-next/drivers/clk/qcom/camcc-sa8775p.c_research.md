# Research: sources/bpf-next/drivers/clk/qcom/camcc-sa8775p.c

Source group: `group-001119-78e12335f2cc`
Grouped report: `Docs/researches/groups/group-001119-78e12335f2cc_research.md`

## `sources/bpf-next/drivers/clk/qcom/camcc-sa8775p.c`
- Purpose: shared `CAM_CC` driver for `qcom,sa8775p-camcc` and `qcom,qcs8300-camcc`, with one code path and runtime patching for the register-layout differences between the two compatibles.
- Important symbols/configuration: PLLs `cam_cc_pll0`, `cam_cc_pll2`, `cam_cc_pll3`, `cam_cc_pll4`, `cam_cc_pll5` use Lucid EVO or Rivian EVO helpers; parent maps mix regular XO, AO XO, sleep clock, and several PLL outputs; RCGs cover CAMNOC, CCI0-3, CSID/CSIPHY, ICP, IFE0/1, IFE-lite, IPE, MCLK0-3, sleep, and XO; `cam_cc_sa8775p_clocks[]` is the exported ID map, with one slot intentionally `NULL` by default for `CAM_CC_TITAN_TOP_ACCU_SHIFT_CLK`.
- Dependencies: depends on `dt-bindings/clock/qcom,qcs8300-camcc.h` for both compatibles, runtime PM, `device_is_compatible()`, `qcom_cc_map()`, `qcom_cc_really_probe()`, and explicit PLL programming helpers such as `clk_lucid_evo_pll_configure()`.
- Integration role: unlike the simpler files, `cam_cc_sa8775p_probe()` actively programs PLLs, rewrites `cmd_rcgr`/`halt_reg`/`enable_reg`/`gdscr` fields for the `qcs8300` variant, drops unsupported clock IDs by setting table entries to `NULL`, installs an extra clock for that variant, and force-enables selected branch clocks before calling the common registration path.
- Risks: probe mutates global static clock structures and the exported clock table at runtime. That is workable for a single platform instance, but it is stateful and fragile. Raw-offset keepalive calls via `qcom_branch_set_clk_en()` are variant-specific and easy to mis-maintain. The shared binding means ABI indices are stable, but `NULL` entries make support matrix mistakes possible if a consumer assumes every ID exists on both compatibles.
- Study notes: this is the clearest example here of Qualcomm reusing one logical camera clock topology across close SoC variants while handling register drift in software. When studying it, focus on the `if (device_is_compatible(...))` block: that is where most nontrivial integration behavior lives.
