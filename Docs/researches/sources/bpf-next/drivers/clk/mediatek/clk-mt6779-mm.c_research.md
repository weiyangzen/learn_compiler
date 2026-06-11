# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6779-mm.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-mm.c`
MT6779 multimedia provider with two gate banks and a large display/MDP/GALS/IPU interconnect clock list. It uses platform-ID probing (`mtk_clk_pdev_probe`) rather than OF match data and depends on shared roots like `mm_sel` and `dpi0_sel`; main risk is the breadth of interconnect clocks, where a single mis-gated GALS/DL clock can cause non-obvious subsystem hangs.
