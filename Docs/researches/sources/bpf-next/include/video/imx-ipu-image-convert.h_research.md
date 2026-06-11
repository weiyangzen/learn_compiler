# Research: sources/bpf-next/include/video/imx-ipu-image-convert.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/imx-ipu-image-convert.h`
Purpose: public asynchronous API for i.MX IPU image conversion, including tiling and rotation. Important symbols are the opaque `struct ipu_image_convert_ctx`, `struct ipu_image_convert_run`, the completion callback typedef, and the lifecycle/API entry points: `adjust`, `verify`, `prepare`, `unprepare`, `queue`, `abort`, and one-shot `ipu_image_convert()`. It depends on `video/imx-ipu-v3.h` and thus IPU image, DMA, rotation, and list types; integration is explicitly aimed at V4L2 streaming paths; risks are ownership-sensitive rules called out in comments (`run` must be dynamically allocated, aborted runs return via callback, formats must already satisfy IPU restrictions). Study note: the header documentation is strong enough to reconstruct the intended queueing model even without the implementation.
