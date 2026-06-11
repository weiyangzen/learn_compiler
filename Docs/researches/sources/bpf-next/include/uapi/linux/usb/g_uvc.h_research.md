# Research: sources/bpf-next/include/uapi/linux/usb/g_uvc.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usb/g_uvc.h`
USB UVC gadget event/response ABI. It defines V4L2-private event IDs for connect/disconnect/stream/setup/data, string index constants, `struct uvc_request_data`, `struct uvc_event`, and `UVCIOC_SEND_RESPONSE`. It depends on `<linux/ioctl.h>`, `<linux/types.h>`, and `<linux/usb/ch9.h>`; the visible use of `V4L2_EVENT_PRIVATE_START` implies external V4L2 context not included here. Risk is hidden dependency on V4L2 constants/types and the union interpretation based on event type.
