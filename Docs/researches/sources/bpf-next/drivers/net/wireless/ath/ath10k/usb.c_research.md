# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/usb.c

Source group: `group-002726-7ed5ac8dc1cf`
Grouped report: `Docs/researches/groups/group-002726-7ed5ac8dc1cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/usb.c`
- Purpose: implements the `ath10k` USB HIF transport, from `usb_driver` probe/disconnect through pipe setup, URB lifecycle, control/BMI/diag messaging, and HTC frame delivery into the core/NAPI path.
- Important symbols and flow: `ath10k_usb_probe()` creates the core with `ATH10K_BUS_USB`, assumes `ATH10K_HW_QCA9377`, installs `ath10k_usb_hif_ops`, then `ath10k_usb_create()` allocates diag buffers and enumerates endpoints into `ath10k_usb_pipe` objects. Data RX is driven by `ath10k_usb_post_recv_transfers()` -> `ath10k_usb_recv_complete()` -> `io_complete_work` -> `ath10k_usb_rx_complete()`. TX is `ath10k_usb_hif_tx_sg()` -> `ath10k_usb_transmit_complete()` -> `ath10k_usb_tx_complete()`.
- Dependencies/integration: sits between Linux USB primitives (`usb_submit_urb`, anchors, control messages, PM hooks) and ath10k subsystems (`core`, `hif`, `htc`, `bmi`, `htt`, NAPI). Service-to-pipe routing is hardcoded in `ath10k_usb_hif_map_service_to_pipe()`, and endpoint-to-logical-pipe routing is hardcoded in `ath10k_usb_get_logical_pipe_num()`.
- Configuration and ABI-relevant details: fixed endpoint addresses and URB pool sizes come from `usb.h`; RX buffers are `4096` bytes; control vendor requests implement BMI and diagnostic register access; only `ATH10K_USB_PIPE_RX_DATA` is actively started on normal bring-up and PM resume.
- Risks: the file explicitly warns USB support is incomplete; control-IN helpers ignore short reads by returning `0` and then copying `size` bytes anyway, so `resp_len` is not a real transferred-length contract; `ath10k_usb_rx_complete()` trusts the skb contains a full HTC header before parsing; TX error paths return an error after taking skb ownership without an obvious completion callback to upper layers; suspend/resume support at HIF level is effectively unsupported.
- Study notes: treat this as transport glue rather than protocol logic. The most useful reading order is probe/create/setup-pipes, then RX/TX completion paths, then control-message helpers, then HIF ops table.
