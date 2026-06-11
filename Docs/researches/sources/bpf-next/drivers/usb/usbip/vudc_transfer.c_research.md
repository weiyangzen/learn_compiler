# Research: sources/bpf-next/drivers/usb/usbip/vudc_transfer.c

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/usb/usbip/vudc_transfer.c`
Core transfer emulation and scheduling: `handle_control_request()` handles standard USB control requests locally, `transfer()` moves bytes between host URBs and gadget requests, and `v_timer()` simulates per-frame progress over `udc->urb_queue`. It depends on gadget request queues, endpoint state in `struct vep`, and tx completion helpers `v_enqueue_ret_submit()` / `v_enqueue_ret_unlink()`. Risks are visible in the approximated bandwidth model (`get_frame_limit()`), explicit `USB_ENDPOINT_XFER_ISOC` non-support (`-EXDEV`), and the subtle lock drop/reacquire around `usb_gadget_giveback_request()`.
