# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6735-vdecsys.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-vdecsys.c`
MT6735 vdec clock/reset provider with two inverse gates and a two-bank reset map for core decode and `smi_larb1`. It uses set and clear registers as both control and apparent status sources, so study the hardware semantics carefully; that register reuse is the main visible risk.
