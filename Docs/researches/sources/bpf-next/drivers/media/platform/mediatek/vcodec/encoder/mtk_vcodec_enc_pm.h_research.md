# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_pm.h

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_pm.h`
- Purpose: declarations for encoder PM helpers.
- Important symbols/configuration: prototypes for init/power/clock functions.
- Dependencies: `mtk_vcodec_enc_drv.h`.
- Integration role: shared between encoder frontend, driver, and codec backends.
- Risks: minimal; purely declarative.
- Study notes: power and clock are separate layers in this stack.
