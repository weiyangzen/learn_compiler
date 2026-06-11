# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8516-apmixedsys.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8516-apmixedsys.c`
- Purpose: MT8516 PLL provider for ARM, MAIN, UNIV, MM, and audio PLLs.
- Key symbols/config: `PLL_B`/`PLL` macros, an MMPLL div table, `plls[]`, and a custom probe that just registers PLLs and exports a onecell provider.
- Integration/deps/risks: `builtin_platform_driver` again signals root-clock importance. The MMPLL div table is the main hardware policy encoded in this file.
