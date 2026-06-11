# Research: sources/bpf-next/include/uapi/linux/usb/gadgetfs.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usb/gadgetfs.h`
Filesystem-based USB gadget userspace ABI. `usb_gadgetfs_event_type`, packed `usb_gadgetfs_event`, and endpoint ioctls (`GADGETFS_FIFO_STATUS`, `GADGETFS_FIFO_FLUSH`, `GADGETFS_CLEAR_HALT`) are the main exposed contract. It depends on `<linux/types.h>`, `<linux/ioctl.h>`, and `<linux/usb/ch9.h>`. Risk is event-driven state-machine complexity on ep0 and shared `'g'` ioctl number space with other gadget interfaces.
