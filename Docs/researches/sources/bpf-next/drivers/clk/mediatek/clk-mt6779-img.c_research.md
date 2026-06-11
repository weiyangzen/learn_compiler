# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6779-img.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-img.c`
MT6779 image leaf with five gates for larbs, DIP, MFB, and WPE_A, all parented from `img_sel`. It is a clean descriptor-only provider; risk is mostly ensuring parent clock names line up with the unseen main MT6779 top generator.
