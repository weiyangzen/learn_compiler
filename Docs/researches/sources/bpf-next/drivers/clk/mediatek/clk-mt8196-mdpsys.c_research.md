# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-mdpsys.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-mdpsys.c`
- Purpose: MT8196 Multimedia Data Path clock provider for `mdpsys0` and `mdpsys1`.
- Key symbols/config: three gate banks, two large gate tables (`mdp_clks[]`, `mdp1_clks[]`), and `need_runtime_pm = true` in both descriptors. Parents are mostly `mdp`, with `clk26m` for `F26M`.
- Integration/deps/risks: OF-based `mtk_clk_simple_probe`; runtime PM matters because these are active multimedia blocks. The duplicated descriptor structure is a maintenance risk, and `GATE_MDP1` intentionally omits `CLK_OPS_PARENT_ENABLE` unlike `GATE_MDP0/2`.
