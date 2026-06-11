# Research: sources/bpf-next/include/uapi/linux/usbip.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usbip.h`
Small header exporting USB/IP device status and transfer-flag constants. `enum usbip_device_status` and `USBIP_URB_*` flags mirror URB metadata packed onto the network protocol between server/client. No struct definitions are present here. Risk is semantic coupling with the USB/IP protocol encoder/decoder elsewhere; the header is a constants bridge, not a full wire-format definition.
