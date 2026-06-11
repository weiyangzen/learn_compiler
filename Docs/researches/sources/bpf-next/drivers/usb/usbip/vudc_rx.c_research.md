# Research: sources/bpf-next/drivers/usb/usbip/vudc_rx.c

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/usb/usbip/vudc_rx.c`
Receive-side USB/IP path: `v_rx_loop()` reads PDUs, validates device state, and dispatches `USBIP_CMD_SUBMIT`/`USBIP_CMD_UNLINK` into local URB objects. Important helpers are `alloc_urb_from_cmd()`, `v_recv_cmd_submit()`, and `v_recv_cmd_unlink()`; they depend on `usbip_common.h` receive helpers, endpoint lookup via `vudc_find_endpoint()`, and timer/tx-queue hooks like `v_kick_timer()` and `v_enqueue_ret_unlink()`. Risks include partially synthesized `urb->pipe` metadata, strict failure escalation to `VUDC_EVENT_ERROR_TCP`, and explicit lack of richer isochronous handling beyond basic validation.
