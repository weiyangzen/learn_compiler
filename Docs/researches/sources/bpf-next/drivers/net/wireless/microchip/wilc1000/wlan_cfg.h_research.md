# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/wlan_cfg.h

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/wlan_cfg.h`
- Purpose: declarations and storage structs for WILC config/WID cache state.
- Important symbols: `struct wilc_cfg_{byte,hword,word,str}`, `struct wilc_cfg_str_vals`, `struct wilc_cfg`, and prototypes for `wilc_wlan_cfg_*`.
- Dependencies/integration: consumed by `wlan.c` and `wlan_cfg.c`; uses `WILC_MAX_ASSOC_RESP_FRAME_SIZE` from `wlan_if.h` and `struct wilc_cfg_rsp` from `wlan.h`.
- Risks/study notes: mostly passive declarations; useful for understanding where parsed firmware state is cached and how string-valued WIDs are backed.
