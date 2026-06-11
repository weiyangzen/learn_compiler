# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6779-vdec.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-vdec.c`
MT6779 video-decoder provider with inverse-gated core and larb clocks split across two banks. It is a small leaf, but the same visible risk pattern remains: correct interpretation of inverse set/clr behavior is essential.
