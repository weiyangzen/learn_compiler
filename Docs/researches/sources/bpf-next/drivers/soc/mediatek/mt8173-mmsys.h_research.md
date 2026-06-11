# Research: sources/bpf-next/drivers/soc/mediatek/mt8173-mmsys.h

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mt8173-mmsys.h`
Purpose: MT8173 routing table and register constants for a more complex display pipeline.

Important symbols/config:
- Many register offsets for OVL, OD, GAMMA, UFOE, DSI, DPI, RDMA, and COLOR routing.
- Uses `BIT()` and `GENMASK()` masks like `MT8173_DPI0_SEL_IN_MASK`, `MT8173_RDMA0_SOUT_COLOR0`.
- `mt8173_mmsys_routing_table[]` includes both “MOUT” and “SEL_IN/SOUT” programming, with comments where zero means choosing a specific branch.

Dependencies/integration:
- Shared by both `mt6795` and `mt8173` driver data in `mtk-mmsys.c`.
- Couples directly to DDP component names encoded in `MMSYS_ROUTE`.

Risks/study notes:
- Some entries use `0` as the routed value while the mask is nonzero; callers must understand that disconnecting later writes zero too, so “selected by zero” is valid on this SoC.
- Reused by another SoC (`mt6795`), so any correction here affects both.
