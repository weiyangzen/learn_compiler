# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-video.c

Source group: `group-002196-5d62f6ac5df9`
Grouped report: `Docs/researches/groups/group-002196-5d62f6ac5df9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-video.c`
Purpose: Generic V4L2 video-node implementation for CAMSS capture outputs. It translates subdev formats into vb2 queue behavior and manages media-pipeline streaming from userspace.

Important symbols/configuration:
- `video_mbus_to_pix_mp()` computes bytes-per-line and sizeimage from `camss_format_info` and alignment.
- `video_remote_subdev()` / `video_get_subdev_format()` pull active format from the upstream subdev graph.
- vb2 ops: `video_queue_setup`, `video_buf_init`, `video_buf_prepare`, `video_buf_queue`, `video_prepare_streaming`, `video_start_streaming`, `video_stop_streaming`, `video_unprepare_streaming`.
- Userspace ioctls: format enumeration, frame-size enumeration, get/set/try format, input selection.
- `__video_try_fmt()` is the format normalization core, including special handling for `line_based` outputs.
- Registration helpers: `msm_video_register()`, `msm_video_unregister()`, `msm_video_release()`.

Dependencies:
- Uses vb2 DMA-SG memory, media-controller graph traversal, V4L2 subdev streaming calls, and `camss_video_ops` callbacks supplied by VFE code.
- Relies on `camss_format_info` tables and `camss-video.h` structures.

Integration role:
- This is the userspace-facing buffer node layer; VFE subdevices expose topology, and this file turns that into capture device nodes.

Risks:
- `video_start_streaming()` walks upstream entities and starts them in order, but stop errors in `video_stop_streaming()` return early after logging, potentially leaving some entities streaming.
- `video_buf_init()` derives chroma plane DMA address for NV12/NV21/NV16/NV61 by arithmetic on plane 0; this assumes contiguous layout matching `sizeimage`.
- Format validation is strict in `video_check_format()` and will reject mismatches between cached video-node format and current upstream subdev format.

Study notes:
- Follow one buffer through `video_buf_queue()` into VFE queueing logic, then back via `vb2_buffer_done()` in VFE ISR paths.
- `line_based` behavior matters for PIX-style outputs where userspace may request custom `bytesperline/sizeimage`.
