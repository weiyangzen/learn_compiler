# Research: sources/bpf-next/drivers/media/usb/uvc/uvc_v4l2.c

Source group: `group-002270-5c21896a6431`
Grouped report: `Docs/researches/groups/group-002270-5c21896a6431_research.md`

## `sources/bpf-next/drivers/media/usb/uvc/uvc_v4l2.c`
Purpose: exposes UVC streams and controls through V4L2 ioctls/file operations. Important symbols are `uvc_pm_get()`/`uvc_pm_put()` for autosuspend+status coupling, format negotiation in `uvc_v4l2_try_format()`, stream parameter handling in `uvc_ioctl_{g,s}_parm()`, dynamic XU mapping via `uvc_ioctl_xu_ctrl_map()`, and the ioctl tables `uvc_ioctl_ops`/`uvc_fops`. Dependencies include vb2, V4L2 core/control/event helpers, USB PM, and UVC control/query helpers declared in `uvcvideo.h`; `CONFIG_COMPAT` adds 32-bit compat marshaling for UVC private ioctls. Integration role: this is the userspace API boundary, translating V4L2 operations into UVC probe/commit, selector-unit input switching, and control transactions. Risks/study notes: many setters require the device to be powered, `s_fmt`/`s_input`/`s_parm` reject active queues, frame interval selection heuristics compensate for non-compliant devices, and compat handlers are ABI-relevant because they manually copy mixed-size structs.
