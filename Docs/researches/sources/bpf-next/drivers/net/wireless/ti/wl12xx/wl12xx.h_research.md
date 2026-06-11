# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/wl12xx.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/wl12xx.h`
Private wl12xx family header carrying chip IDs, minimum supported FW versions for single-role and multi-role images, descriptor/link/station sizing, clock enums, and firmware status wire formats. `struct wl12xx_priv` holds board-level config and clock choices; `struct wl12xx_fw_status` and `struct wl12xx_fw_packet_counters` describe the FW status block read by common code. Integration role is ABI/configuration glue between wl12xx-specific code and wlcore boot/runtime logic. Risk/study note: version constants are enforcement inputs for boot validation, and packed status layout must match the exact firmware branch.
