# Research: sources/bpf-next/drivers/clk/qcom/lpasscc-sc7280.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/lpasscc-sc7280.c`
- Purpose: simple LPASS CC driver for SC7280 top-level and QDSP6SS clocks, split across two MMIO regions.
- Important symbols: only four branch clocks are modeled (`lpass_top_cc_lpi_q6_axim_hs_clk`, `lpass_qdsp6ss_core_clk`, `lpass_qdsp6ss_xo_clk`, `lpass_qdsp6ss_sleep_clk`); `lpass_cc_top_sc7280_desc` and `lpass_qdsp6ss_sc7280_desc` are registered from separate resource indices.
- Dependencies: uses `qcom_cc_probe_by_index()` rather than manual regmap mapping, plus runtime PM and PM clocks (`iface`) to access the device.
- Integration role: probe powers the block, optionally registers the QDSP6SS clock region when not in `qcom,adsp-pil-mode`, then always registers the top-CC region. `subsys_initcall()` makes the driver available early.
- Risks: `lpass_regmap_config` is reused and mutated between the first and second region registration; the QDSP halt bits are marked `BRANCH_HALT_SKIP`, so software will not validate those gates toggling, which can hide integration mistakes.
- Study notes: this file is intentionally small and mostly a region-splitting wrapper around the generic QCOM CC infrastructure.
