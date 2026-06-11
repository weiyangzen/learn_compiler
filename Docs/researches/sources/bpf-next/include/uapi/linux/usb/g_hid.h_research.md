# Research: sources/bpf-next/include/uapi/linux/usb/g_hid.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usb/g_hid.h`
USB HID gadget-specific ioctl ABI. `MAX_REPORT_LENGTH`, `struct usb_hidg_report`, and ioctls `GADGET_HID_READ_GET_REPORT_ID` / `GADGET_HID_WRITE_GET_REPORT` define the userspace GET_REPORT response path for `/dev/hidg*`. It depends on `<linux/types.h>` and shares ioctl namespace `'g'` with gadgetfs and printer gadget headers. Risk is modest: fixed max report size and subtle `userspace_req` semantics for persistent vs one-shot report answers.
