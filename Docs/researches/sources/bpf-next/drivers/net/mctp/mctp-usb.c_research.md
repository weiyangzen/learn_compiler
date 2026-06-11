# Research: sources/bpf-next/drivers/net/mctp/mctp-usb.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mctp/mctp-usb.c`
Purpose: MCTP-over-USB driver for DSP0283 devices, mapping a USB interface to one MCTP netdev and using bulk URBs for both directions.

Important symbols/config: `struct mctp_usb`, `struct mctp_usb_hdr` from `<linux/usb/mctp-usb.h>`, `MCTP_USB_XFER_SIZE`, `MCTP_USB_MTU_MIN/MAX`, and delayed RX retry `RX_RETRY_DELAY`. TX prepends the transport header (`id`, `len`) and submits a shared `tx_urb`; RX parses one or more framed packets from a USB transfer buffer.

Dependencies/integration: Uses USB bulk endpoints discovered by `usb_find_common_endpoints`, netdev per-cpu dstats (`NETDEV_PCPU_STAT_DSTATS`), and MCTP netdev registration with `MCTP_PHYS_BINDING_USB`. Queue open/stop drives URB lifetime.

Risks: Only one TX URB and one RX URB exist, so device/stack must tolerate serialized traffic. RX reparses possibly multiple packets via `skb_clone`, which is efficient but subtle if header validation changes. Deferred RX resubmission is required for atomic-context allocation/submit failures. Study notes: `mctp_usb_in_complete` is the core parser; `mctp_usb_start_xmit` and completion handling define TX ownership.
