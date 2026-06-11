# Research: sources/bpf-next/include/linux/usb/mctp-usb.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/mctp-usb.h`
- Purpose: common protocol definitions for the MCTP-over-USB transport binding.
- Important symbols: packed `struct mctp_usb_hdr` and transport constants `MCTP_USB_XFER_SIZE`, `MCTP_USB_BTU`, MTU min/max, and DMTF vendor ID.
- Dependencies/integration: shared between host and gadget implementations handling MCTP framing over USB bulk transfers.
- Risks/study notes: `len` is only one byte, so `MCTP_USB_MTU_MAX` is derived from `U8_MAX - sizeof(header)`; endianness of `id` is explicit big-endian.
