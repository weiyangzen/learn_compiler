# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_xgmac.c

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene/xgene_enet_xgmac.c`
- Purpose: XGMII/10G MAC and PCS implementation for the original X-Gene driver.
- Important symbols/config: indirect PCS access, XGMAC reset/init, pause control, MSS programming for TSO, GPIO-assisted link detection, and exported `xgene_xgmac_ops`/`xgene_xgport_ops`.
- Dependencies/integration: selected for XGMII mode, pairs with CLE/RSS setup from `xgene_enet_cle.c`, and uses delayed work rather than phylib for link monitoring.
- Risks/study notes: PCS indirect access failures only log and continue; link state can be suppressed by GPIO `rxlos`/`sfp`; `pr_info` in CLE bypass is noisier than the rest of the driver and looks like leftover debug output.
