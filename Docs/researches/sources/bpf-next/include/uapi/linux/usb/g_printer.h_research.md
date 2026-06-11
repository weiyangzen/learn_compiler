# Research: sources/bpf-next/include/uapi/linux/usb/g_printer.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usb/g_printer.h`
USB printer gadget ioctl/status ABI. It defines printer status bits (`PRINTER_NOT_ERROR`, `PRINTER_SELECTED`, `PRINTER_PAPER_EMPTY`) plus status get/set ioctls. Integration is with the USB printer gadget userspace endpoint. Risk is low; the main note is shared `'g'` ioctl namespace coordination with other gadget headers.
