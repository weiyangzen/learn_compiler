# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_main.h

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_main.h`
- Purpose: primary private header for the original X-Gene driver.
- Important symbols/config: queue/ring counts, buffer sizes, ring-number/bufnum defaults per port/gen, `struct xgene_enet_desc_ring`, ops vtables, and `struct xgene_enet_pdata`.
- Dependencies/integration: all original-xgene source files share this state; it also pulls in `xgene_enet_hw.h`, CLE definitions, and ring2 definitions.
- Risks/study notes: the size and breadth of `xgene_enet_pdata` show this is a multi-mode driver with many runtime branches; study this header first to understand how per-mode ops swap behavior.
