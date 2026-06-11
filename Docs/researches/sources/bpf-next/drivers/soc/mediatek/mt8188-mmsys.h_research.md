# Research: sources/bpf-next/drivers/soc/mediatek/mt8188-mmsys.h

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mt8188-mmsys.h`
Purpose: MT8188 VDO0/VDO1 multimedia topology data, including routing and reset lookup tables.

Important symbols/config:
- Includes public `linux/soc/mediatek/mtk-mmsys.h` and reset DT bindings for MT8188 reset indices.
- Large register/mask set for VDO0 path selection among OVL, RDMA, DITHER, DSC, VPP MERGE, DSI, DP.
- `mmsys_mt8188_vdo0_rst_tb[]` and `mmsys_mt8188_vdo1_rst_tb[]` map DT reset IDs to packed reset-bit numbers via `MMSYS_RST_NR`.
- Separate routing tables for VDO0 and VDO1 domains.

Dependencies/integration:
- `mtk-mmsys.c` consumes both routing tables and reset tables for `mediatek,mt8188-vdosys0` and `...vdosys1`.
- VDO1 table connects MDP RDMA inputs through merge blocks into `ETHDR_MIXER`, then to DPI/DP outputs.

Risks/study notes:
- The VDO0 route `MMSYS_ROUTE(DITHER0, MERGE0, ... MT8188_SEL_IN_DP_INTF0_FROM_DISP_DITHER0)` looks semantically odd because the selector constant name mentions DP_INTF0, not VPP merge; worth cross-checking against hardware docs if behavior is suspect.
- This header is the densest routing description in the subset; understanding domain split between VDO0 and VDO1 is key.
