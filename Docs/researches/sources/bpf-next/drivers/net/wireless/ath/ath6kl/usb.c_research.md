# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/usb.c

Source group: `group-002751-e7a5cd6f70e8`
Grouped report: `Docs/researches/groups/group-002751-e7a5cd6f70e8_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/usb.c`
- Purpose: USB HIF implementation for ath6kl. It provides BMI/diag control transfers, bulk/int endpoint setup, URB pool management, async tx/rx completion, and USB probe/disconnect/PM hooks.
- Important symbols/config: `struct ath6kl_usb` owns endpoint pipes, diag control buffers, a workqueue, and backpointer to core. `struct ath6kl_usb_pipe` tracks URB pools and completion queues per logical pipe. `ath6kl_usb_ops` exposes the USB transport vtable, using pipe-based HTC (`ATH6KL_HTC_TYPE_PIPE`) instead of mailbox mode.
- Dependencies: built on Linux USB core APIs (`usb_control_msg`, bulk URBs, anchors, endpoint descriptors). It calls core entry points like `ath6kl_core_create/init/cleanup/destroy`, `ath6kl_core_rx_complete()`, and `ath6kl_core_tx_complete()`. Firmware file declarations at the bottom mirror init-time expectations for USB-supported hardware.
- Integration role: transport backend for USB variants. Probe creates the transport, discovers endpoints, allocates URB pools, creates the core object, sets HIF ops and transport-specific parameters (`block_size`, `bmi.max_data_size`), then hands control to core init.
- Risks: URB pool depletion causes immediate send failure. RX/TX completion work runs asynchronously from URB callbacks and depends on correct skb ownership handoff. USB control-message BMI/diag paths copy through shared buffers; callers must serialize correctly through the higher layers. Suspend/resume support is shallow compared with SDIO and explicitly does not support cfg80211 WoW.
- Study notes: unlike SDIO, USB has no scatter implementation and relies on endpoint pipe mapping (`ath6kl_usb_map_service_pipe()`) for QoS separation. Study the logical pipe map first, then URB lifecycle, then control-message-based BMI/diag access.
