# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/acx.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/acx.h`
Defines wl18xx-specific ACX IDs, interrupt masks, statistics blocks, peer capability structs, AP sleep config, dynamic trace config, and time-sync config. This is a firmware ABI header: almost every struct is `__packed` and consumed by `acx.c`, debugfs statistics export, and main driver sizing (`wl->stats.fw_stats_len`). Important symbols include `WL18XX_HOST_IF_LEN_SIZE_FIELD`, `WL18XX_ACX_EVENTS_VECTOR`, `WL18XX_INTR_MASK`, large `wl18xx_acx_statistics`, and `wlcore_acx_peer_cap`. Risk/study note: the stats tree is extensive and reused by macro-generated debugfs files, so any field-order mismatch would break user-visible counters.
