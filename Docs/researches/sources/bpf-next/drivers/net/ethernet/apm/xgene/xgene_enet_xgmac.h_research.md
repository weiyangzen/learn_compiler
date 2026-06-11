# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_xgmac.h

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_xgmac.h`
- Purpose: XGMII/AXGMAC/PCS register map and constants.
- Important symbols/config: AXGMAC config bits, PCS control/reset bits, XG-specific pause thresholds, stats/drop registers, and block offsets for MAC/PCS windows.
- Dependencies/integration: used by `xgene_enet_xgmac.c` and by shared setup code choosing XGMII resources.
- Risks/study notes: these constants define the 10G hardware programming contract and are central when tracing link bring-up or pause/PCS behavior.
