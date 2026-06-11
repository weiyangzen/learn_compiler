# Research: sources/bpf-next/drivers/usb/misc/iowarrior.c

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/iowarrior.c`
- Purpose: full-featured character-device driver for multiple Code Mercenaries IO-Warrior HID-like USB devices, supporting read/write, poll, and ioctls.
- Important symbols/config: the large product ID table, queue constants `MAX_INTERRUPT_BUFFER` and `MAX_WRITES_IN_FLIGHT`, `struct iowarrior`, and UAPI-facing ioctl support through `<linux/usb/iowarrior.h>`.
- Dependencies: interrupt URBs, HID `GET_REPORT`/`SET_REPORT` control requests, wait queues, anchored URBs for async writes, and a custom devnode path under `usb/`.
- Integration role: interface 0 gets de-duplicated input reports, some products use synchronous control-message writes, newer/full-speed variants use async interrupt-out URBs, and `IOW_GETINFO` exposes descriptor-derived metadata to userspace.
- Risks: input queue overflow drops the oldest packet and only signals it via `overflow_flag`; several probe-time USB control/message results are ignored; the driver is single-open and heavily stateful, so unplug/open/write races are managed manually with `present`, `opened`, anchors, and wait queues.
- Study notes: report size is not always the endpoint max packet size; for several products and interface 0 the code overrides it to fixed logical report lengths.
