# Research: sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_pro.h

Source group: `group-002363-a6ac78982fb6`
Grouped report: `Docs/researches/groups/group-002363-a6ac78982fb6_research.md`

## `sources/bpf-next/drivers/net/can/usb/peak_usb/pcan_usb_pro.h`
- **Purpose:** Protocol/header definitions for PCAN-USB Pro and reused pieces for FD-family control/endpoint layout.
- **Important symbols/config:** Vendor request IDs (`PCAN_USBPRO_REQ_*`), endpoint numbers (`PCAN_USBPRO_EP_*`), firmware/bootloader info structs, record type IDs (`PCAN_USBPRO_*`), packed wire structs for command/RX/TX/status/timestamp records, and `union pcan_usb_pro_rec`.
- **Dependencies/integration:** Consumed by both `pcan_usb_pro.c` and `pcan_usb_fd.c`. The packed structs are the wire-format ABI between driver and device firmware.
- **Risks:** Record IDs map into fixed-size decoding tables in `pcan_usb_pro.c`; adding new firmware record types requires coordinated table updates or they become “unsupported/unhandled.”
- **Study notes:** The RX/TX record families encode DLC via the record type (`MSG8/4/0`) plus `len` fields; status records carry both a state bitmask and packed error counters in `err_frm`.
