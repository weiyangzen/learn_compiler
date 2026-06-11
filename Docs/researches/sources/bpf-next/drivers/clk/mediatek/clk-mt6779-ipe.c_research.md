# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6779-ipe.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-ipe.c`
MT6779 IPE provider exposing gates for larbs, subcom, FD, FE, RSC, and DPE. Its integration pattern matches other leaf drivers exactly, and the study value is in seeing how MediaTek split image processing between `imgsys` and `ipesys` on newer SoCs.
