# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8365-venc.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-venc.c`
- Purpose: MT8365 video-encoder gate provider.
- Key symbols/config: one inverse set/clear bank with two gates: encoder and JPEG encoder, both from `mm_sel`.
- Integration/deps/risks: OF-simple provider. As with `vdec`, correctness mostly reduces to bit/ID mapping.
