# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/mac.c

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/mac.c`
- Purpose: v2 MAC reset, speed programming, station address programming, and RX/TX enable control.
- Important symbols/config: `xge_mac_set_speed` programs interface, duplex, async-read wait, RGMII clock select, and FIFO threshold based on `pdata->phy_speed`; `xge_mac_enable/disable` toggle `TX_EN`/`RX_EN`.
- Dependencies/integration: depends on CSR helpers from `enet.c` and bitfield helpers/macros from `mac.h`; called during port init, link adjustment, and open/close.
- Risks/study notes: behavior is only as correct as the bitfield helpers in `mac.h`; default case folds all non-10/100 speeds into 1G handling.
