# Research: sources/bpf-next/drivers/soc/mediatek/mt8167-mmsys.h

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mt8167-mmsys.h`
Purpose: MT8167-specific display routing definitions for the MMSYS driver.

Important symbols/config:
- Register offsets like `MT8167_DISP_REG_CONFIG_DISP_OVL0_MOUT_EN` and `...DSI0_SEL_IN`.
- Route selection values such as `MT8167_DITHER_MOUT_EN_RDMA0` and `MT8167_RDMA0_SOUT_DSI0`.
- `mt8167_mmsys_routing_table[]` encodes allowed `from -> to` display paths via `MMSYS_ROUTE`.

Dependencies/integration:
- Depends on `struct mtk_mmsys_routes` and `MMSYS_ROUTE` from the shared MMSYS header.
- Consumed by `mtk-mmsys.c` through `mt8167_mmsys_driver_data`.

Risks/study notes:
- Contains both mux-output and mux-input entries for the same logical edge; both may need programming for a valid pipe.
- No reset or auxiliary config here, only routing.
