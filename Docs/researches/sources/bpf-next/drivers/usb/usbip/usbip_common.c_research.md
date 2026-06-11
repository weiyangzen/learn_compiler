# Research: sources/bpf-next/drivers/usb/usbip/usbip_common.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/usbip_common.c`
- Purpose: shared USB/IP core helpers for debugging, PDU packing/endian conversion, TCP receive, URB flag mapping, and iso/xbuf transfer handling.
- Important symbols: `usbip_debug_flag` and sysfs attr; `usbip_pack_pdu()`, `usbip_header_correct_endian()`, `usbip_recv()`, `usbip_recv_iso()`, `usbip_pad_iso()`, `usbip_recv_xbuff()`.
- Dependencies: sockets, USB URB structures, `uapi/linux/usbip.h`, event handler hooks.
- Integration role: this is the protocol/transport layer used by stub, VHCI, and VUDC codepaths.
- Risks: many wire-facing hardening checks live here; notable visible fixes clamp `number_of_packets` on replies and validate iso descriptor lengths/offsets before unpacking or padding to avoid OOB access on malicious packets.
- Study notes: USB/IP maintains its own stable `USBIP_URB_*` flag namespace and maps to kernel `URB_*` flags in both directions, insulating the wire protocol from kernel-internal flag changes.
