# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/htc.h

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc.h`
- Purpose: central public header for the ath9k HTC/USB stack: host-target wire structs, driver-private state, queue definitions, debug macros, and subsystem prototypes.
- Important symbols: packed target protocol structs (`tx_frame_hdr`, `ath9k_htc_target_vif`, `ath9k_htc_target_sta`, stats structs); queue/type constants (`ATH9K_HTC_*`); major state holders `ath9k_htc_rx`, `ath9k_htc_tx`, `ath9k_htc_priv`; SKB control accessor `HTC_SKB_CB`.
- Dependencies: Linux USB, firmware, netdevice, mac80211, LEDs, and internal ath9k headers `common.h`, `htc_hst.h`, `hif_usb.h`, `wmi.h`.
- Integration role: shared contract across HTC driver files and between transport, WMI/HTC messaging, TX/RX, beaconing, debugfs, LEDs, power save, and BTCOEX.
- Risks: many packed structs are on-wire ABI and endian-sensitive; changing field order/size is high-risk. Debug-stat macros depend on `drv_priv` existence.
- Study notes: `ath9k_htc_priv` is the key map of subsystem ownership and scheduling objects.
