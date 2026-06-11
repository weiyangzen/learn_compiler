# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8365-mfg.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-mfg.c`
- Purpose: MT8365 GPU MFG gate provider for the main 3D clock and MBIST diagnostic clock.
- Key symbols/config: two register banks, with bank 1 using `mtk_clk_gate_ops_no_setclr` at offset `0x280`; parents are `mfg_sel` and `mbist_diag_sel`.
- Integration/deps/risks: OF-simple provider. The no-setclr second bank is the main hardware-specific detail to verify.
