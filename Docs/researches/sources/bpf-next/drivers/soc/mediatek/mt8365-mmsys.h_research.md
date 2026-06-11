# Research: sources/bpf-next/drivers/soc/mediatek/mt8365-mmsys.h

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mt8365-mmsys.h`
Purpose: MT8365 display routing constants and route table.

Important symbols/config:
- Offsets for OVL0, RDMA0/1, DITHER0, COLOR0, DSI0, DPI0, and LVDS system config.
- Shared `MT8365_DISP_MS_IN_OUT_MASK` mask is reused across most selectors.
- `mt8365_mmsys_routing_table[]` includes LVDS pixel clock selection for `RDMA1 -> DPI0`.

Dependencies/integration:
- Used by `mtk-mmsys.c` as the MT8365 route table.
- Route entries align with the MT8365 mutex component map in `mtk-mutex.c`.

Risks/study notes:
- `MT8365_DPI0_SEL_IN_RDMA1` is defined twice identically; harmless but noisy.
- Uses zero-valued selections for some “from” choices, so disconnect semantics depend on route mask/value conventions.
