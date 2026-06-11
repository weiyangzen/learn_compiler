# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/wmi.h

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/wmi.h`
Purpose: protocol/schema header for ath9k_htc WMI commands, events, and driver-side control state. Important symbols: packed wire structs (`wmi_cmd_hdr`, `wmi_fw_version`, `wmi_event_swba`, `wmi_event_txstatus`), command/event enums, batching limits (`MAX_CMD_NUMBER`, `MAX_RMW_CMD_NUMBER`), and `struct wmi` fields for sequencing, pending events, and multi-write/RMW staging. Dependencies/integration: shared by `wmi.c` and HTC-facing command helpers; macros `WMI_CMD` / `WMI_CMD_BUF` wrap common request patterns with fixed `HZ*2` timeout. Risks/study notes: packed/network-endian fields matter; `struct wmi` mixes mutex, spinlock, tasklet, and completion state, so ordering assumptions in callers are part of the API surface.
