# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/acx.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/acx.c`
- Purpose: wl12xx-specific ACX command wrapper currently for host interface bitmap configuration.
- Important symbols/config: `wl1271_acx_host_if_cfg_bitmap()` allocates `struct wl1271_acx_host_config_bitmap`, fills `host_cfg_bitmap`, and sends `ACX_HOST_IF_CFG_BITMAP`.
- Dependencies/integration: uses `wl1271_cmd_configure()` from wlcore; called during wl12xx hardware init to enable host-side features such as RX FIFO and SDIO TX padding.
- Risks/study notes: tiny file but functionally important because host/FW interface mode must be set before memory configuration.
