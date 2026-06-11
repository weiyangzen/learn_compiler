# Research: sources/bpf-next/include/uapi/linux/usbdevice_fs.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usbdevice_fs.h`
usbfs userspace API header for direct USB device access via `/dev/bus/usb`. It defines transfer structs, URB structs/flags, connect/hub/driver/claim/stream/query structs, capability flags, and a large ioctl set (`USBDEVFS_*`) including compat-oriented `*32` forms referenced but not defined in this snippet. Integration is with libusb-like low-level userspace stacks. Risks are high ABI sensitivity around pointer-bearing structs, asynchronous URB lifecycle handling, and partial visibility here because compat structs/macros are declared but not shown.
