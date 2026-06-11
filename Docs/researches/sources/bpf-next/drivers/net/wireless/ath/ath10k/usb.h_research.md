# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/usb.h

Source group: `group-002726-7ed5ac8dc1cf`
Grouped report: `Docs/researches/groups/group-002726-7ed5ac8dc1cf_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/usb.h`
- Purpose: shared USB transport definitions for ath10k, including endpoint constants, control request IDs, pipe IDs, transport-owned structs, and diag command wire layouts.
- Important symbols/configuration: `TX_URB_COUNT`, `RX_URB_COUNT`, `ATH10K_USB_RX_BUFFER_SIZE`; endpoint address macros for ctrl/data/int in/out; diag request IDs `ATH10K_USB_CONTROL_REQ_*`; `enum ath10k_usb_pipe_id` defines the logical TX/RX lanes consumed by `usb.c`.
- Data structures: packed little-endian diag structs (`ath10k_usb_ctrl_diag_cmd_{read,write}`, `ath10k_usb_ctrl_diag_resp_read`) are the USB control-message ABI; `struct ath10k_usb_pipe` holds the per-endpoint URB freelist, anchor, thresholds, workqueue item, and completion queue; `struct ath10k_usb` is the per-device USB private state behind `ar->drv_priv`.
- Dependencies/integration: depends on Linux USB/list/spinlock/skbuff types and on `struct ath10k`; `ath10k_usb_priv()` is the bridge from generic core object to USB-specific state.
- Risks/study notes: `urb_cnt`/`urb_list_head` are protected only by `cs_lock`, so any future access outside that discipline is a race; `struct ath10k_urb_context` contains an `ar` field unused in the shown code; this header is the canonical map for endpoint numbering and diagnostic control-message layout when tracing USB bring-up.
