# Research: sources/bpf-next/drivers/usb/renesas_usbhs/mod_host.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/mod_host.c`
- Purpose: USB HCD implementation for the same controller, including root-hub emulation, URB scheduling, pipe reuse across devices/endpoints, and host-mode attach/detach interrupts.
- Important symbols/config: `struct usbhsh_hpriv`, `usbhsh_device` / `usbhsh_ep` mapping layer, `usbhsh_urb_enqueue()/dequeue()`, DCP setup/data/status stage helpers, root hub ops (`usbhsh_hub_status_data()`, `usbhsh_hub_control()`), and `hc_driver usbhsh_driver`.
- Dependencies/integration: uses common/fifo/pipe layers plus USB core HCD APIs; host mode is selected and started by `common.c` hotplug logic through `mod.c`.
- Risks/study notes: hardware limits are central here: few address slots, few pipes, and no isochronous support in enqueue; control transfers synchronously wait for setup completion; pipe reuse requires careful toggle preservation (`usbhsh_endpoint_sequence_save()`).
