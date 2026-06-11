# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/ring.c

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/ring.c`
- Purpose: descriptor-ring initialization plus DMA interrupt mask control for v2.
- Important symbols/config: `xge_setup_desc` builds a circular next-descriptor chain, `xge_update_{tx,rx}_desc_addr` programs ring base addresses, and `xge_intr_{enable,disable}` manage DMA interrupt sources.
- Dependencies/integration: relies on descriptor format from `ring.h` and CSR writes from `enet.c`; called from probe/open and timeout recovery.
- Risks/study notes: assumes power-of-two ring size for index masking; interrupt control is very coarse, with only a combined TX/RX enable mask.
