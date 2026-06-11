# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-ufs_ao.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-ufs_ao.c`
- Purpose: MT8196 UFS AO clock and reset provider for UFSHCI, UniPro, and PHY-side always-on logic.
- Key symbols/config: two gate banks (`ufsao0/1_cg_regs`), reset-bank offsets `0x48` and `0x148`, and reset ID remapping through `ufsao_rst_idx_map`.
- Integration/deps/risks: OF-based `mtk_clk_simple_probe`; parents are `ufs`, `aes_ufsfde`, and `clk26m`. The reset map is the main ABI surface here, so bank numbering must remain aligned with `mediatek,mt8196-resets.h`.
