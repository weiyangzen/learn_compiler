# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt2701-bdp.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt2701-bdp.c`
MT2701 BDP clock provider with two gate banks and inverse set/clear semantics (`mtk_clk_gate_ops_setclr_inv`) for display/bridge pipeline clocks. It is a plain `mtk_clk_simple_probe()` data-driven leaf plus a simple reset bank descriptor at `0x34`; risk is that these inverse semantics must match hardware exactly or enable/disable behavior in display blocks will invert.
