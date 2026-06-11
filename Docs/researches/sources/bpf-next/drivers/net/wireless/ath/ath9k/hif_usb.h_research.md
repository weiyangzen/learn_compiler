# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/hif_usb.h

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/hif_usb.h`
- Purpose: USB HIF constants, firmware naming rules, endpoint IDs, queue/URB sizing, and transport-private structs.
- Important symbols: firmware path/version macros (`HTC_FW_PATH`, `MAJOR_VERSION_REQ`, `FIRMWARE_MINOR_IDX_*`); endpoint constants `USB_WLAN_TX_PIPE` etc.; transport sizing constants (`MAX_TX_URB_NUM`, `MAX_RX_BUF_SIZE`, `MAX_PKT_NUM_IN_TRANSFER`); structs `tx_buf`, `rx_buf`, `hif_usb_tx`, `cmd_buf`, `hif_device_usb`.
- Dependencies: consumed by `hif_usb.c` and transitively by `htc.h`; uses kernel USB, skbuff, list, spinlock, completion primitives through included headers there.
- Integration role: private ABI between the HTC USB core and the USB transport implementation.
- Risks: transport state is spread across flags, anchors, counters, and partial-RX fields (`remain_skb`, `rx_remain_len`, `rx_transfer_len`, `rx_pad_len`); invariants are implicit.
- Study notes: `IS_AR7010_DEVICE()` treats both `AR9280_USB` and `AR9287_USB` as the AR7010-style firmware family selector.
