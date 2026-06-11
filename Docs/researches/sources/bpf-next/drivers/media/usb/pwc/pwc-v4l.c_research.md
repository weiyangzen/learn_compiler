# Research: sources/bpf-next/drivers/media/usb/pwc/pwc-v4l.c

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc-v4l.c`
- Purpose: V4L2 ioctl/control implementation for `pwc`, including custom controls, format negotiation, frame size/rate enumeration, and stream parameter handling.
- Important symbols: control definitions/configs for white balance, contour, backlight, flicker, noise reduction, user/factory restore, motor pan/tilt; `pwc_init_controls()` populates the handler from live camera defaults; `pwc_g_volatile_ctrl()` refreshes cached auto values; `pwc_s_ctrl()` translates control writes into USB messages; `pwc_vidioc_try_fmt()`/`pwc_s_fmt_vid_cap()`/`pwc_s_parm()` drive mode selection; `pwc_ioctl_ops` is the exported ioctl table.
- Dependencies: V4L2 control core, low-level USB control helpers from `pwc-ctrl.c`, mode sizing from `pwc-misc.c`, many request/formatter macros from unseen `pwc.h`.
- Integration role: this is the main userspace control plane layered above the USB command backend and below `video_ioctl2`.
- Risks: control semantics vary significantly by codec family; several “GET_* is unreliable” comments indicate hardware quirks; raw pixel formats are family-dependent and partially constrained in `TRY_FMT`.
- Study notes: caching fields like `last_*_update` and `*_valid` are important for volatile controls; custom IDs use `V4L2_CID_USER_BASE | 0xf000` offseting, so ABI stability depends on that mapping remaining unchanged.
