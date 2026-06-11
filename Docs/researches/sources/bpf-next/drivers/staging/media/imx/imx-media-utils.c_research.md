# Research: sources/bpf-next/drivers/staging/media/imx/imx-media-utils.c

Source group: `group-003334-0dc19af80255`
Grouped report: `Docs/researches/groups/group-003334-0dc19af80255_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-media-utils.c`
- Purpose: shared format table and helper layer for all i.MX media blocks: FourCC/mbus lookup, enumeration, colorimetry normalization, mbus-to-pix conversion, DMA buffer helpers, graph traversal, and pipeline stream control.
- Key symbols: `pixel_formats[]` defines supported YUV/RGB/raw/bayer formats plus IPU-internal-only variants; lookup/enumeration helpers are `imx_media_find_*` and `imx_media_enum_*`.
- Format logic: `imx_media_init_mbus_fmt()` fills default mbus format/colorimetry; `imx_media_try_colorimetry()` sanitizes colorspace/xfer/ycbcr/quantization; `imx_media_mbus_fmt_to_pix_fmt()` applies alignment and computes `bytesperline`/`sizeimage`.
- Graph/pipeline helpers: `imx_media_pipeline_pad()` and `imx_media_pipeline_subdev()` recursively walk enabled graph edges; `imx_media_pipeline_set_stream()` wraps `__media_pipeline_start/stop` around a subdevice `s_stream` call.
- Other utilities: coherent DMA scratch-buffer alloc/free; `imx_media_grp_id_to_sd_name()` names internal subdevices; `imx_media_add_video_device()` appends to the master vdev list.
- Risks/study notes: `pixel_formats[]` contains duplicate `V4L2_PIX_FMT_XRGB32` entries, one flagged `ipufmt`; callers must pass the right selection mask to disambiguate. Alignment in `imx_media_mbus_fmt_to_pix_fmt()` directly affects buffer sizes and burst constraints across capture paths.
