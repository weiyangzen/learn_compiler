# Research: sources/bpf-next/drivers/clk/qcom/gcc-milos.c

Source group: `group-001136-1ea951cbf8da`
Grouped report: `Docs/researches/groups/group-001136-1ea951cbf8da_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-milos.c`
Purpose: full Global Clock Controller description for the Qualcomm Milos SoC. It registers PLLs, root clock generators, mux/divider stages, branch gates, reset lines, DFS-capable RCGs, and power domains, then exposes them through `qcom_cc_probe()` for the `qcom,milos-gcc` DT compatible.

Important symbols/configuration: the file is structured in layers. The DT input clock enum must stay aligned with the binding order; the second enum names internal parent IDs used by `parent_map` tables. Core sources are `gcc_gpll0/2/4/6/7/9`, with `gcc_gpll0_out_even` as a post-divider. Many `clk_rcg2` instances define rate plans for QUPv3, SDCC, UFS, PCIe, USB, PDM, and GP clocks via `freq_tbl` arrays. Pipe/reference selectors use `clk_regmap_mux`, read-only divide-by-2/postdiv stages use `clk_regmap_div`, and large numbers of `clk_branch` gates provide the actual consumer-facing clocks. `gcc_milos_clocks[]`, `gcc_milos_resets[]`, `gcc_milos_gdscs[]`, `gcc_milos_dfs_clocks[]`, and `gcc_milos_critical_cbcrs[]` are the integration tables that make the driver usable by the common QCOM clock framework. `use_rpm = true` and `driver_data` indicate RPM-backed behavior plus special handling for critical CBCRs and DFS RCGs.

Dependencies/integration role: depends on QCOM clock framework internals from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-*`, `gdsc.h`, and `reset.h`, plus DT clock IDs from `qcom,milos-gcc.h`. Integration is almost entirely data-driven: the probe path is just `qcom_cc_probe(pdev, &gcc_milos_desc)` and init is `subsys_initcall`, which means the clock controller is expected early enough for platform bring-up.

Risks: correctness is dominated by register offsets, enable bits, halt-check policy, and binding/index alignment. The comment on DT order is critical: changing enum order silently misbinds parents. Shared tables reused across multiple QUP instances reduce duplication but make copy/paste mistakes harder to spot. Fractional divider literals such as `4.5` and `2.5` in `freq_tbl` entries imply reliance on `F(...)` macro semantics outside this file. Power-domain settings (`GDSC` flags like `VOTABLE`, `POLL_CFG_GDSCR`, `RETAIN_FF_ENABLE`) are hardware-specific and wrong settings would cause suspend/resume or bring-up failures rather than obvious compile-time errors.

Study notes: read this as a catalog, not an algorithm. Follow one subsystem end-to-end: parent map -> `clk_rcg2` source -> optional mux/divider -> branch gate -> clock index in `gcc_milos_clocks[]` -> reset/GDSC entries if present. The final descriptor tables are the best summary of what the driver exports. The “critical CBCR” list is especially important because those clocks are preserved regardless of consumer reference counting.
