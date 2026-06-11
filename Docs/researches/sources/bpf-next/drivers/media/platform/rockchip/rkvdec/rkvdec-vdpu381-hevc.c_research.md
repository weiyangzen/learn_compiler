# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu381-hevc.c

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu381-hevc.c`
- Purpose: VDPU381-specific HEVC backend that marshals V4L2 SPS/PPS/scaling/RPS state into the hardware format and launches frame-based decode.
- Important symbols: packed SPS/PPS/tile packet structs (`rkvdec_hevc_sps`, `rkvdec_hevc_pps`, `rkvdec_sps_pps_packet`), `struct rkvdec_hevc_priv_tbl`, `set_ref_valid()`, `rkvdec_hevc_validate_sps()`, and `rkvdec_vdpu381_hevc_fmt_ops`.
- Dependencies/integration: uses HEVC common helpers for scaling lists, tile computations, RPS assembly, and reference-buffer lookup; registers are defined in `rkvdec-vdpu381-regs.h`; selected via `vdpu381_coded_fmts[]`.
- Risks/study notes: the backend explicitly tolerates missing SPS long/short-term RPS controls by warning and decoding anyway, with a comment that output may be wrong; `set_ref_valid()` only handles IDs 0..14 because the register bitfield exposes 15 validity bits, so the DPB/register contract is worth checking carefully.
