# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8192-mdp.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-mdp.c`
Purpose: multimedia data path gate provider. Important symbols: two banks, MDP engines and async relay gates, single descriptor. Dependencies/integration: DT compatible `mediatek,mt8192-mdpsys`, parent `mdp_sel`, simple probe/remove. Risks/study notes: mostly a direct gate list; useful as the MDP-side counterpart to `clk-mt8192-mm.c`.
