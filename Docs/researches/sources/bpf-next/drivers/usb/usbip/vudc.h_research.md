# Research: sources/bpf-next/drivers/usb/usbip/vudc.h

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/vudc.h`
- Purpose: shared structures for the USB/IP virtual USB device controller, which lets the host machine emulate a USB gadget over USB/IP.
- Important symbols: endpoint/request wrappers (`struct vep`, `struct vrequest`), queued URB wrapper `struct urbp`, tx queue item `struct tx_item`, `struct vudc` containing gadget state, endpoint array, timers, URB queue, tx queue, and shared `usbip_device`.
- Dependencies: USB gadget framework, platform devices, timers, `usbip_common.h`.
- Integration role: header binds together VUDC device, RX/TX, transfer scheduling, and sysfs code.
- Risks: endpoint capabilities and queue state are emulated in software; protocol, timer, and gadget-driver callbacks all share `struct vudc`, so lock discipline matters.
- Study notes: `VIRTUAL_ENDPOINTS` is fixed at ep0 + 15 IN + 15 OUT; transfer scheduling has an explicit `transfer_timer` abstraction with `RUNNING/IDLE/STOPPED` states.
