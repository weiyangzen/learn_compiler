# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_rxdesc.c

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/rtl8723b_rxdesc.c`
- Purpose: post-Rx PHY-stat accounting for UI-style RSSI and link-quality averages.
- Important symbols: `rtl8723b_process_phy_info`, `process_rssi`, `process_link_qual`.
- Dependencies/integration: called from the SDIO receive path after ODM parses PHY status into `recv_frame` attributes.
- Risks/study notes: the averaging accumulators grow monotonically until `update_req` resets them, so long runtimes could overflow `total_num`/`total_val` depending on their underlying types.
