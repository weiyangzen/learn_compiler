# Research: sources/bpf-next/drivers/soc/mediatek/mt8183-mmsys.h

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mt8183-mmsys.h`
Purpose: MT8183-specific MMSYS routing plus one software reset register definition.

Important symbols/config:
- Route-related offsets near `0xf00+`, e.g. `MT8183_DISP_OVL0_MOUT_EN`, `...DPI0_SEL_IN`, `...RDMA1_SOUT_SEL_IN`.
- Route values for OVL-to-2L, RDMA-to-DPI, DITHER-to-DSI, etc.
- `MT8183_MMSYS_SW0_RST_B` is exported for reset controller setup in `mtk-mmsys.c`.

Dependencies/integration:
- Routing table `mmsys_mt8183_routing_table[]` is wired into MT8183 driver data.
- Reset offset is reused by MT6795/MT8173 in the shared C file.

Risks/study notes:
- Not all defined selector constants appear in the route table; the header is partly broader than currently used routes.
- Includes routing for both direct and staged paths, so pipeline bring-up likely depends on multiple matching entries.
