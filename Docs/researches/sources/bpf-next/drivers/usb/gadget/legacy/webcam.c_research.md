# Research: sources/bpf-next/drivers/usb/gadget/legacy/webcam.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/webcam.c`
- Purpose: defines a legacy UVC webcam gadget with built-in YUY2 and MJPEG format/frame descriptors and configures the `uvc` function instance accordingly.
- Important symbols/config: module params `streaming_interval`, `streaming_maxpacket`, `streaming_maxburst`; large static descriptor graph for VC/VS headers, 360p/720p uncompressed and MJPEG frames, and `uvcg_streaming_header`.
- Dependencies/integration: uses `u_uvc.h` and `uvc_configfs.h`; `webcam_bind()` populates `f_uvc_opts` with endpoint parameters and descriptor lists, builds linked lists of formats/frames, assigns strings, and registers one configuration.
- Risks: many static descriptor objects and list insertions mean duplicate initialization across repeated bind/unbind cycles would merit scrutiny; hard-coded resolutions/bitrates are examples, not negotiated dynamically; no explicit OTG descriptor support in this wrapper.
- Study notes: `webcam_bind()` is the map from static descriptor constants to runtime `f_uvc_opts`; the descriptor tables are the main payload of this file.
