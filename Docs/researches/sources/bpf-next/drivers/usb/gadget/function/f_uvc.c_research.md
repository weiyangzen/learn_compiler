# Research: sources/bpf-next/drivers/usb/gadget/function/f_uvc.c

Source group: `group-003418-221a57338000`
Grouped report: `Docs/researches/groups/group-003418-221a57338000_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_uvc.c`
- Purpose: USB Video Class gadget function that bridges USB control/streaming state to a V4L2 video-output device and configfs-defined UVC descriptors.
- Important symbols/configuration: static VC/VS interface descriptors, streaming endpoint templates for FS/HS/SS, `uvc_copy_descriptors()` for descriptor materialization, `uvc_function_setup()`/`uvc_function_ep0_complete()` for control-event forwarding, and lifecycle hooks `uvc_function_connect()`/`uvc_function_disconnect()`.
- Dependencies: `uvc.h`, `uvc_configfs.h`, `uvc_v4l2.h`, `uvc_video.h`, V4L2 core/event APIs, USB composite framework, and configfs-provided descriptor graphs/extensions.
- Integration role: bind allocates endpoints, patches streaming packet settings from `f_uvc_opts`, clones configfs descriptors for each speed, preallocates ep0 request storage, registers a V4L2 device, and initializes the video pipeline; altsetting changes emit `UVC_EVENT_CONNECT`, `STREAMON`, `STREAMOFF`, and `DISCONNECT` events to userspace.
- Risks: userspace is part of the control path, so setup completion depends on external response flow; bind/unbind performs multi-stage cleanup with waits/timeouts for clean disconnects, reflecting nontrivial lifetime risk; missing configfs header linkage returns `-ENOENT`/`-EBUSY`.
- Study notes: `uvc_function_setup()` rewrites `wIndex` so userspace sees normalized interface identifiers instead of raw composite offsets; superspeed autoconfig intentionally passes SS endpoint descriptors first to reserve UDC resources for burst/mult requirements.
