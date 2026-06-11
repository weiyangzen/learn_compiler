# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6735-infracfg.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-infracfg.c`
MT6735 infra clock/reset provider combining a gate table and a mapped reset description (`rst_idx_map`) for named reset lines. It depends on `mtk_clk_simple_probe()` plus dt-binding IDs from both clock and reset headers; study note: this file is a good example of how reset-bank offsets and logical reset IDs are translated into flat bank/bit indices.
