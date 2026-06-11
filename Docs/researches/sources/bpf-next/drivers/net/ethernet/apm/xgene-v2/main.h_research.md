# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/main.h

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/main.h`
- Purpose: private v2 driver header tying together resources, stats, private data, and subsystem headers.
- Important symbols/config: `struct xge_resource`, `struct xge_stats`, `struct xge_pdata`, MTU/frame constants, and MDIO setup/removal prototypes.
- Dependencies/integration: includes MAC, ENET, ring, and ethtool headers; all v2 source files use `xge_pdata` as their shared state.
- Risks/study notes: compact compared with the older xgene driver, which makes it a useful orientation file for the v2 design.
