# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/hif_usb.c

Source group: `group-002761-b5a0196ee9af`
Grouped report: `Docs/researches/groups/group-002761-b5a0196ee9af_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/hif_usb.c`
- Purpose: USB transport implementation for ath9k_htc devices, covering probe, firmware loading, URB lifecycle, TX aggregation, RX stream parsing, suspend/resume, and disconnect.
- Important symbols: USB ID table `ath9k_hif_usb_ids`; TX callbacks/path `hif_usb_send_*`, `__hif_usb_tx`, `hif_usb_tx_cb`; RX callbacks `ath9k_hif_usb_rx_cb`, `ath9k_hif_usb_reg_in_cb`, stream parser `ath9k_hif_usb_rx_stream`; URB alloc/dealloc helpers; firmware flow `ath9k_hif_request_firmware`, `ath9k_hif_usb_download_fw`, `ath9k_hif_usb_firmware_cb`; driver hooks `ath9k_hif_usb_probe`, suspend/resume, disconnect.
- Dependencies: USB core, firmware API, `htc.h`/`hif_usb.h`, skbuff APIs, and ath9k HTC callbacks (`ath9k_htc_rx_msg`, `ath9k_htc_txcompletion_cb`, `ath9k_htc_hw_*`).
- Integration role: concrete `ath9k_htc_hif` transport backend bridging USB endpoints to the higher HTC/WMI stack.
- Risks: many lock/anchor/state interactions; TX uses pooled URBs plus a separate mgmt path, RX has partial-frame reassembly across URBs via `remain_skb`. These are the most failure-prone maintenance areas.
- Study notes: firmware naming falls back across minor versions, and some devices first enumerate as storage and need `send_eject_command()` before real probe.
