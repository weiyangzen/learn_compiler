# Research: sources/bpf-next/drivers/soc/mediatek/mt8192-mmsys.h

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mt8192-mmsys.h`
Purpose: MT8192-specific MMSYS route definitions.

Important symbols/config:
- Offsets for OVL MOUT, RDMA selection/output, CCORR/AAL, DITHER/DSI, plus `MT8192_MMSYS_OVL_MOUT_EN`.
- Route values cover OVL0 to OVL_2L0, OVL_2L0 to RDMA0, OVL_2L2 to RDMA4, CCORR to AAL0, DITHER0 to DSI0.
- `mmsys_mt8192_routing_table[]` mixes classic mux programming and OVL “GO” control bits.

Dependencies/integration:
- Used by `mtk-mmsys.c` as MT8192 route data with MT8186-style reset offset.
- Shares component naming conventions with the mutex and DDP code.

Risks/study notes:
- Like MT8186, some links need both mux choice and OVL control bits.
- `ffs()`-based level handling elsewhere in the tree makes correct route ordering important for expected pipeline semantics.
