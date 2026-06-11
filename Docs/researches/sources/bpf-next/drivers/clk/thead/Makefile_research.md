# Research: sources/bpf-next/drivers/clk/thead/Makefile

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/thead/Makefile`
- Single-object build rule: `obj-$(CONFIG_CLK_THEAD_TH1520_AP) += clk-th1520-ap.o`.
- This means AP and VO support share the same object and Kconfig gate.
- There is no finer build split for PLL/divider/gate helpers; all logic lives in one compilation unit.
