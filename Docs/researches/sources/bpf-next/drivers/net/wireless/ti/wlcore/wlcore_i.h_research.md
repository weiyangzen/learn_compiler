# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/wlcore_i.h

Source group: `group-002918-f0ccc77e2b64`
Grouped report: `Docs/researches/groups/group-002918-f0ccc77e2b64_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/wlcore_i.h`
- Purpose: internal core header for shared driver-private types, flags, limits, vif/link/station data, firmware status representation, and helper macros.
- Important symbols/configuration:
  - Driver-wide limits and IDs: `WLCORE_MAX_LINKS`, `WL12XX_MAX_ROLES`, `WL12XX_INVALID_LINK_ID`, `WL12XX_SYSTEM_HLID`, `NUM_TX_QUEUES`.
  - State/flag enums: `enum wlcore_state`, `enum wl12xx_fw_type`, `enum wl12xx_flags`, `enum wl12xx_vif_flags`.
  - Core private types: `struct wl_fw_status`, `struct wl1271_if_operations`, `struct wl1271_ap_key`, `struct wl1271_link`, `struct wl1271_station`, `struct wl12xx_vif`.
  - Queue/rate/timeout constants: `WL1271_PS_STA_MAX_PACKETS`, `SESSION_COUNTER_*`, TX queue watermarks, `HW_HT_RATES_OFFSET`.
  - Iteration and conversion helpers: `wl1271_station()`, `wl12xx_vif_to_data()`, `wl12xx_wlvif_to_vif()`, `wl12xx_for_each_wlvif*`.
- Dependencies:
  - Includes `conf.h` and `ini.h`; relies on mac80211 types in vif/station structs and work items.
  - TX code uses many fields from `wl1271_link` and `wl12xx_vif`, especially queue heads/counts, rate indices, HLIDs, flags, and `links_map`.
- Integration role:
  - Defines the per-vif/per-link/per-station model that the TX scheduler operates on.
  - Encodes firmware-visible session/rate/queue concepts into driver state before they are translated by `tx.c`.
- Risks:
  - Many structures end with state that must survive recovery (`persistent[0]` comment); careless layout changes can break save/restore assumptions.
  - Link/vif queue counts are duplicated summary state over actual SKB queues; divergence is a recurring correctness hazard.
  - Flags and role/HLID IDs are bitmask-driven; invalid IDs can easily cause silent corruption if checks are bypassed.
- Study notes:
  - `wl12xx_vif` and `wl1271_link` are the most relevant types for understanding TX scheduling.
  - The iteration macros explain how `tx.c` walks active interfaces and STA/AP subsets without exposing list mechanics everywhere.
