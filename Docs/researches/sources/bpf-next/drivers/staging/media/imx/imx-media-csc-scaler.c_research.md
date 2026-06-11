# Research: sources/bpf-next/drivers/staging/media/imx/imx-media-csc-scaler.c

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-media-csc-scaler.c`
- Purpose: mem2mem V4L2 device around IPUv3 image-convert hardware, providing colorspace conversion, scaling, rotation, and flips through `v4l2_m2m`.
- Key symbols: `struct ipu_csc_scaler_ctx` stores per-open-instance queue formats, control handler, rotation state, sequence counter, and prepared `ipu_image_convert_ctx`; `device_run()` queues one conversion job, `ipu_ic_pp_complete()` finishes it.
- Format/control model: source/destination queue state lives in `ipu_csc_scaler_q_data`; `ipu_csc_scaler_try_fmt()` calls `ipu_image_convert_adjust()` to let IPU constraints rewrite formats. `V4L2_CID_ROTATE`, `HFLIP`, `VFLIP` are translated by `ipu_degrees_to_rot_mode()` and may require format dimension swaps.
- Buffering/streaming: `v4l2_m2m` owns both queues; `ipu_csc_scaler_start_streaming()` only prepares the conversion context once both queues stream. On prepare failure it flushes queued buffers back as `QUEUED`, while runtime job failures complete buffers as `ERROR`.
- Dependencies/integration: consumes `imx_media_enum_pixel_formats()` for user-visible formats and the IPU image-convert API for actual hardware setup/queueing. Registered by `imx-media-dev.c` as a standalone `/dev/video*` mem2mem node.
- Risks/study notes: `ipu_image_from_q_data()` appears to set `ycbcr_enc` twice, with the second branch likely meant for `quantization`; that is worth verifying. Rotation control changes can implicitly rewrite queue formats and return `-EBUSY` if either queue already owns buffers, so user-visible behavior hinges on queue lifecycle.
