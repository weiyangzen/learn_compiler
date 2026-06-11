# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_cle.c

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_cle.c`
- Purpose: programs the X-Gene classifier/preclassifier tree and RSS tables, mainly for XGMII/10G operation.
- Important symbols/config: converts software node/dbptr descriptions into hardware DRAM images, initializes a hard-coded IPv4 RSS parse tree, fills RSS secret keys/IDT, and exports `xgene_cle3in_ops`.
- Dependencies/integration: uses the CLE register/format definitions from `xgene_enet_cle.h` and is wired in by `xgene_enet_main.c` when `phy_mode == XGMII`.
- Risks/study notes: `xgene_enet_cle_init` stores pointers to stack-allocated `kn` and `dbptr` objects into `pdata->cle.ptree`; setup happens before return, but the persistent pointers become dangling afterward and are unsafe if reused later.
