# Research: sources/bpf-next/include/uapi/linux/usb/raw_gadget.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usb/raw_gadget.h`
Raw Gadget UAPI for emulating a USB device against a chosen UDC from userspace. Important parts are `usb_raw_init`, event enums/`usb_raw_event`, endpoint capability/limit/info structs, `usb_raw_ep_io`, endpoint info array sizing constants, flag helpers, and a broad ioctl set for init/run/event fetch/EP0 I/O/endpoint enablement/configuration/halt control. It depends on `<asm/ioctl.h>`, `<linux/types.h>`, and `<linux/usb/ch9.h>`. Risks are protocol/state correctness, variable-length ioctl payload handling, and close coupling to UDC endpoint capability matching.
