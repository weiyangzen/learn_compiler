# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_usb.h

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_usb.h`
- Purpose: USB-side constants, control/interrupt request structs, RX/TX/interrupt state containers, and exported USB-layer APIs.
- Important symbols/configuration: endpoint IDs, control request IDs, transfer-size/count limits, `struct usb_req_read_regs`, `struct usb_req_write_regs`, `struct usb_req_rfwrite`, `struct zd_usb_interrupt`, `struct zd_usb_rx`, `struct zd_usb_tx`, `struct zd_usb`.
- Dependencies/integration: consumed by chip/MAC code and implemented in `zd_usb.c`; constants like `USB_MAX_IOREAD16_COUNT` bound the batching logic in chip register helpers.
- Risks: `req_buf[64]` is intentionally tight and guarded with `BUILD_BUG_ON`/`BUG_ON`; `read_regs.buffer` is fixed at `USB_MAX_EP_INT_BUFFER`; `in_async`/`urb_async_waiting` define a fragile write-batching state machine.
- Study notes: endpoint 4 (`EP_REGS_OUT`) is reused for register and RF command traffic; queue watermarks are small (`HIGH=5`, `LOW=2`), reflecting limited USB TX concurrency.
