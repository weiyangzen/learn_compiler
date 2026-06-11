# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/acx.h

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/acx.h`
- Purpose: wl12xx-specific ACX structures and event/statistics definitions layered on wlcore.
- Important symbols/config: `WL12XX_ACX_ALL_EVENTS_VECTOR` / `WL12XX_INTR_MASK` define interrupt policy; `struct wl12xx_acx_statistics` and nested structs describe firmware statistics exposed via debugfs.
- Dependencies/integration: included by wl12xx main/debugfs code and by consumers that read firmware stats.
- Risks/study notes: these structures are packed firmware ABI mirrors; debugfs field mapping in `debugfs.c` assumes exact layout stability.
