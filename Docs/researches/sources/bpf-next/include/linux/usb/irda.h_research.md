# Research: sources/bpf-next/include/linux/usb/irda.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/irda.h`
- Purpose: protocol/descriptor definitions for USB IrDA bridge devices.
- Important symbols: class/subclass request constants, capability bitmaps for data size/window/turnaround/baud/BOFs, packed `struct usb_irda_cs_descriptor`, and inbound/outbound header formats.
- Dependencies/integration: shared by USB IrDA class drivers parsing class-specific descriptors and interpreting framing/status bytes.
- Risks/study notes: many fields are bit-encoded capability masks rather than scalar values; packed/on-wire structs and speed/BOF nibble semantics are easy to misread without the IrDA USB spec nearby.
