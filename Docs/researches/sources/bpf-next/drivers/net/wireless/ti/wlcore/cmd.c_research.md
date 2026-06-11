# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/cmd.c

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/cmd.c`
- Purpose: implements the wlcore firmware command path plus most role/link/template/key helper commands. It is the driver’s main bridge from Linux/mac80211 state into packed firmware command messages.
- Core flow: `__wlcore_cmd_send()` writes a DMA-safe command buffer to `wl->cmd_box_addr`, triggers firmware via `wl->ops->trigger_cmd()`, polls `REG_INTERRUPT_NO_CLEAR` for `WL1271_ACX_INTR_CMD_COMPLETE`, optionally reads back a response, then ACKs the interrupt. `wlcore_cmd_send_failsafe()` treats unexpected firmware status codes as fatal and queues recovery.
- Important state/symbols: restart guard (`WLCORE_STATE_RESTARTING`), ELP guard (`WL1271_FLAG_IN_ELP`), polling constants, command status validation against `MAX_COMMAND_STATUS`, and recovery hookup via `wl12xx_queue_recovery_work()`.
- Role/link lifecycle: role enable/disable/start/stop functions manage firmware role IDs and host link IDs (`hlid`). `wl12xx_allocate_link()` / `wl12xx_free_link()` update link bitmaps under `wl->wl_lock`, preserve packet/security counters across recovery/resume, and connect link state to TX queue cleanup.
- Template/key handling: template builders create or fetch 802.11 frames from mac80211 (`ieee80211_nullfunc_get`, `ieee80211_probereq_get`, `ieee80211_pspoll_get`) and push them through `CMD_SET_TEMPLATE`. Key setters translate Linux key material to firmware layout, notably swapping TKIP MIC order to match firmware expectations.
- Event/config integration: `wlcore_cmd_wait_for_event_or_timeout()` polls both mailbox event vectors with runtime PM held; regdomain config builds firmware channel bitmaps from `wiphy->bands`; ROC/channel-switch/fwlog/generic-cfg functions route higher-level features into firmware commands.
- Risks: heavy reliance on polling and synchronous command completion; many paths assume caller already serialized broader state; invalid firmware statuses trigger recovery broadly; some commands accept timeouts as benign (`remove_peer`) due to firmware quirks; packed command layout and endian conversions are ABI-sensitive.
- Study notes: follow `wl1271_cmd_send()` first, then trace one role-start path and one template path; the command layer is also where policy leaks in (rate masks, hidden SSID behavior, recovery padding, regdomain filtering).
