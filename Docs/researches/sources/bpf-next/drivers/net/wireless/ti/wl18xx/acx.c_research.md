# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/acx.c

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/acx.c`
Implements wl18xx-specific ACX configure commands for host interface bitmap, checksum offload, statistics clear, peer HT mode/capabilities, interrupt notifications, RX BA filtering, AP sleep, dynamic FW traces, and time sync. Each function allocates a packed ACX payload, fills fields from `wl`, `wlvif`, or private config, and sends it through `wl1271_cmd_configure()`. Integration role is extending the common wlcore ACX layer with wl18xx-only firmware objects and op hooks used from init, power management, HT updates, and debugfs. Risks/study points: most calls are fire-and-forget configuration writes with minimal validation; `wl18xx_acx_set_peer_cap()` depends on exact HT capability bit semantics plus the private `WL12XX_HT_CAP_HT_OPERATION` bit.
