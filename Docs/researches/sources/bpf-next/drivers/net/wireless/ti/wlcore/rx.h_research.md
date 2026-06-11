# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/rx.h

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/rx.h`
- Purpose: RX ABI/header definitions for wlcore firmware descriptors, buffer layout, and filter APIs.
- Important symbols/configuration: defines descriptor bitfields (`WL1271_RX_DESC_*`), buffer-size extraction masks, alignment flags, RX classes, `enum wl_rx_buf_align`, and packed `struct wl1271_rx_descriptor`.
- Dependencies: pulls in `<linux/bitops.h>` and relies on `struct wl1271`, `struct wl_fw_status`, `struct wl12xx_rx_filter`, and `enum nl80211_band` from broader wlcore/kernel headers.
- Integration role: shared format contract between transport-independent RX code and firmware/hardware-specific helpers.
- Risks: bit definitions are ABI-sensitive; any mismatch with firmware descriptor encoding would break RSSI, encryption, or sizing logic. Prototype name mismatch is visible: header declares `wl1271_rate_to_idx`, implementation exports `wlcore_rate_to_idx`.
- Study notes: the descriptor status comments are worth reading alongside `wl1271_rx_status()` to see which fields are consumed vs ignored.
