# Research: sources/bpf-next/drivers/usb/gadget/function/uvc_v4l2.c

Source group: `group-003420-38763599e2b9`
Grouped report: `Docs/researches/groups/group-003420-38763599e2b9_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/uvc_v4l2.c`
- Purpose: implements the V4L2 userspace interface for the UVC gadget video node: format negotiation, frame enumeration, buffer ioctls, stream control, and event subscription for control requests.
- Important symbols: format helpers `to_uvc_format()`, `find_format_by_pix()`, `find_closest_frame_by_size()`; ioctl handlers like `uvc_v4l2_try_format()`, `uvc_v4l2_streamon()`, `uvc_v4l2_subscribe_event()`; exported tables `uvc_v4l2_ioctl_ops` and `uvc_v4l2_fops`.
- Dependencies/integration: consumes descriptor/configfs state via `uvc->header->formats`; delegates queue operations to `uvc_queue.c`; coordinates stream state with `uvcg_video_enable()/disable()` and control path helpers such as `uvc_function_setup_continue()`.
- Risks: several lookups key on format type and frame indices assembled elsewhere, so malformed configfs descriptor graphs can surface as `-EINVAL`; `uvc_v4l2_set_format()` computes `video->bpp` using the old width before updating `video->width`; only the UVC app handle may own `UVC_EVENT_SETUP`.
- Study notes: `TRY_FMT` is configuration-driven, not hardware-probing; frame interval reporting converts 100 ns UVC intervals into V4L2 fractions.
