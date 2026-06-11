# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_drv_if.c

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_drv_if.c`
- Purpose: codec-agnostic decoder dispatch layer between the V4L2 context and codec-specific backends.
- Important symbols/configuration: `vdec_if_init()` selects `ctx->dec_if` by input FOURCC and hardware architecture; `vdec_if_decode()` enforces DMA alignment requirements; `vdec_if_get_param()` serializes queries with `mtk_vdec_lock`; `vdec_if_deinit()` wraps backend teardown with hardware enable/disable.
- Dependencies: codec-specific exported interfaces such as `vdec_vp9_slice_lat_if`, hardware power helpers, and current-context tracking (`mtk_vcodec_set_curr_ctx`).
- Integration role: this is the narrow public entry point used by the higher decoder driver layer; it hides per-codec implementation details.
- Risks: incorrect FOURCC/hardware selection can bind the wrong backend; decode path requires 64-byte bitstream alignment and 512-byte framebuffer alignment, so callers must match those assumptions.
- Study notes: VP9 stateless (`V4L2_PIX_FMT_VP9_FRAME`) is explicitly wired to the LAT backend while legacy `V4L2_PIX_FMT_VP9` uses a different interface.
