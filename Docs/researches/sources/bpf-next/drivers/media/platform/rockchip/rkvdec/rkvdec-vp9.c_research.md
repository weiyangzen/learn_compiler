# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vp9.c

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vp9.c`
- Purpose: VP9 backend for the older/common RKVDEC block, including probability-table packing, reference/segmentation state tracking across frames, hardware register programming, and post-decode probability adaptation.
- Important symbols: `struct rkvdec_vp9_priv_tbl` (probs + dual segmaps), `struct rkvdec_vp9_ctx` (probability tables, frame contexts, current/last frame metadata, count tables, regs), `rkvdec_vp9_run_preamble()`, `config_registers()`, `rkvdec_vp9_done()`, and exported ops `rkvdec_vp9_fmt_ops`.
- Dependencies/integration: consumes V4L2 VP9 frame and compressed-header controls plus lib helpers such as `v4l2_vp9_fw_update_probs()`, `v4l2_vp9_adapt_coef_probs()`, and `v4l2_vp9_adapt_noncoef_probs()`; uses the legacy register layout from `rkvdec-regs.h`.
- Risks/study notes: this file is stateful across frames, unlike the H.264/HEVC stateless backends, so `cur`/`last`, segmap flipping, and frame-context refresh rules are the core study path; probability/count packing is hardware-specific and brittle, and resolution must exactly match the already-selected decoded format or `validate_dec_params()` fails.
