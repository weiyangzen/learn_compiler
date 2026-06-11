# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8365-cam.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-cam.c`
- Purpose: MT8365 camera/image-subsystem gate provider.
- Key symbols/config: one bank, `GATE_CAM`, and eight gates covering larb, cam, camtg, senif, camsv, fdvt, and wpe, all parented from `mm_sel`.
- Integration/deps/risks: OF-simple provider keyed by `mediatek,mt8365-imgsys`. Minimal logic; errors would mainly come from DT clock ID or bit-position mismatch.
