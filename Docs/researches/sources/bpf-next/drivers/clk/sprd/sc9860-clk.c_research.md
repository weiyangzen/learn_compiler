# Research: sources/bpf-next/drivers/clk/sprd/sc9860-clk.c

Source group: `group-001183-7dd92bf5380a`
Grouped report: `Docs/researches/groups/group-001183-7dd92bf5380a_research.md`

## `sources/bpf-next/drivers/clk/sprd/sc9860-clk.c`
- Purpose: full clock topology description for the Spreadtrum SC9860, spanning PMU gates, PLLs, AP/AON domains, multimedia blocks, and bus/peripheral gate controls.
- Important symbols/config: heavy use of `SPRD_*` declaration macros; descriptor groups such as `sc9860_pmu_gate_desc`, `sc9860_pll_desc`, `sc9860_ap_clk_desc`, `sc9860_aon_prediv_desc`, `sc9860_*_gate_desc`; OF match table `sprd_sc9860_clk_ids`; probe flow `sc9860_clk_probe()`.
- Dependencies: shared Spreadtrum helpers in `common/composite/div/gate/mux/pll`, DT bindings from `sprd,sc9860-clk.h`, and platform-driver OF probing.
- Integration role: each compatible string corresponds to a separate hardware clock controller region and exports a `clk_hw_onecell_data` block for DT consumers; the file also encodes internal parent-child relationships across those regions by name.
- Risks: the file is extremely table-dense and fragile to naming mismatches; visible parent-name inconsistencies exist, such as `"clk-twpll-128m"`/`"clk-twpll-153m6"` in `ca53_ts_parents` while nearby clocks use `"twpll-128m"` naming, and `"ext-rc0-100m"` vs `"ext-rco-100m"` spellings; no per-clock registration error handling beyond shared probe; some gate arrays use duplicated or similar names that are hard to audit.
- Study notes: the structure is repetitive but systematic: declare clocks, collect `sprd_clk_common *` arrays for regmap backfill, populate indexed `clk_hw_onecell_data`, wrap in `sprd_clk_desc`, then map compatible strings to descriptors. Following one domain end-to-end, such as `aon-prediv` or `cam-gate`, is the fastest way to understand the pattern.
