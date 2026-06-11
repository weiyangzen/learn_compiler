# Research: sources/bpf-next/include/uapi/linux/usb/functionfs.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usb/functionfs.h`
Large userspace ABI for FunctionFS gadget functions. Key pieces are descriptor/strings magic values and flags, USB descriptor helper structs, Microsoft OS descriptor structs, `usb_ffs_dmabuf_transfer_req`, the documented on-wire format for descriptor/string blobs, event type enum plus `usb_functionfs_event`, and endpoint ioctls including DMABUF attach/detach/transfer. It depends on `<linux/const.h>`, `<linux/types.h>`, `<linux/ioctl.h>`, and `<linux/usb/ch9.h>`. Risks are format-version/flag negotiation, userspace needing to build packed multi-section blobs exactly, and lifetime/synchronization concerns for ep0 events and DMABUF-backed transfers.
