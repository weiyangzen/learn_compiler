# Research: sources/bpf-next/drivers/media/usb/au0828/au0828-video.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/au0828/au0828-video.c`
- Purpose: analog video/VBI implementation for AU0828, including vb2 queues, V4L2 ioctls, isochronous USB streaming, input/tuner control, timeout recovery, and suspend/resume handling.
- Important symbols: isoc lifecycle `au0828_init_isoc()` / `au0828_uninit_isoc()`, copy path `au0828_isoc_copy()` plus `au0828_copy_video()` / `au0828_copy_vbi()`, analog stream control `au0828_analog_stream_enable/reset/disable`, V4L2 open/close/ioctl handlers, and registration `au0828_analog_register()`.
- Dependencies/integration: depends on the bridge register API, I2C-tunneled subdevices through V4L2 calls, media-controller hooks, and shared buffer types from `au0828.h`. Video and VBI share one underlying isoc stream and reference count via `streaming_users`.
- Risks: stream recovery includes a “greenscreen” heuristic that resets analog streaming if the copied frame looks bad; this is device-specific and fragile. Close-time logic tries not to power down shared tuner resources while DVB/ALSA may still use them, so multi-function coordination is delicate. Isochronous framing/parsing is highly format-specific.
- Study notes: the driver only exposes `V4L2_PIX_FMT_UYVY` at fixed 720x480 in visible code; format negotiation mostly clamps to that hardware path.
