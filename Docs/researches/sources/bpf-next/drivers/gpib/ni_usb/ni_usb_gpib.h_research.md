# Research: sources/bpf-next/drivers/gpib/ni_usb/ni_usb_gpib.h

Source group: `group-001307-5ca02c59bb3f`
Grouped report: `Docs/researches/groups/group-001307-5ca02c59bb3f_research.md`

## `sources/bpf-next/drivers/gpib/ni_usb/ni_usb_gpib.h`
- Purpose: local ABI for the NI USB GPIB driver: USB IDs, endpoint numbers, protocol IDs, control requests, packet helpers, and the private structs shared with `ni_usb_gpib.c`.
- Important symbols: `ni_usb_priv` holds USB interface pointers, URBs, EOS state, mutexes, timer, product ID, and REN state; `ni_usb_status_block` models device responses; `ni_usb_register` models register transactions.
- Protocol configuration: enumerates device/product IDs for NI USB-B/HS/HS+, KUSB-488A, and MC USB-488; also encodes bulk packet IDs like `NIUSB_REG_WRITE_ID`, `NIUSB_IBRD_STATUS_ID`, and control requests like `NI_USB_WAIT_REQUEST` and `NI_USB_STOP_REQUEST`.
- Dependencies and integration: includes Linux USB/timer/mutex headers plus `gpibP.h`; inline helpers such as `ni_usb_bulk_register_write()`, `ni_usb_bulk_register_read()`, and `ni_usb_bulk_termination()` are the low-level packet builders used by the C file.
- Status model: `ni_usb_ibsta_monitor_mask` defines which GPIB `ibsta` bits the interrupt/polling path monitors, tying device protocol status back to the generic GPIB core flags.
- Risks/study notes: the header mixes device knowledge and wire-format helpers, so it is both a protocol map and a mini packet library; several “UNKNOWN” subdevice/register enums document incomplete reverse engineering rather than stable vendor documentation.
