# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec.h

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec.h`
- Purpose: shared public/private driver header for Rockchip decoder core and backend modules.
- Important symbols: central object models (`struct rkvdec_dev`, `struct rkvdec_ctx`, `struct rkvdec_variant`, `struct rkvdec_coded_fmt_desc`, `struct rkvdec_coded_fmt_ops`, `struct rkvdec_aux_buf`), image-format enum `RKVDEC_IMG_FMT_*`, and helper declarations such as `rkvdec_run_preamble()` and `rkvdec_schedule_watchdog()`.
- Dependencies/integration: every backend includes this header; it provides the interface boundary between the core driver and codec-specific implementations.
- Risks/study notes: `ctx->priv` is backend-defined and untyped here, so backend/core coordination relies on strict call ordering; `colmv_offset` and decoded-buffer size expansion are central to all reference-capable codecs and worth tracking through `rkvdec_fill_decoded_pixfmt()`.
