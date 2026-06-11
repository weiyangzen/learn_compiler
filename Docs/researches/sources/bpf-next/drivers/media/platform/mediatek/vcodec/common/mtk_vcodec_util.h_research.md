# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_util.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_util.h`
- Purpose: shared utility declarations, debug macros, and small DMA buffer structs.
- Important symbols: `struct mtk_vcodec_mem`, `mtk_vcodec_fb`, logging macros (`mtk_v4l2_err/debug`, `mtk_vcodec_err/debug`), and prototypes for reg/mem/current-context helpers.
- Dependencies/integration: consumed broadly across decoder/common code; debug macro behavior changes substantially with `CONFIG_DEBUG_FS`.
- Risks/study notes: `pr_fmt` is redefined here, affecting any translation unit that includes it after other logging expectations.
