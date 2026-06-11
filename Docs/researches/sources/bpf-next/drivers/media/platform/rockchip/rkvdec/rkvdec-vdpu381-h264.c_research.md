# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu381-h264.c

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu381-h264.c`
- Purpose: VDPU381-specific stateless H.264 backend that validates SPS, builds hardware-private parameter tables, programs registers, and starts decode.
- Important symbols: hardware-facing SPS/PPS packet structs (`rkvdec_sps`, `rkvdec_pps`, `rkvdec_sps_pps`), `struct rkvdec_h264_priv_tbl` (CABAC table, scaling list, param sets, RPS), `struct rkvdec_h264_ctx`, and backend ops `rkvdec_vdpu381_h264_fmt_ops`.
- Dependencies/integration: consumes V4L2 H.264 controls, common helpers from `rkvdec-h264-common.h`, CABAC data from `rkvdec-cabac.h`, RCB addresses from `rkvdec-rcb.h`, and register definitions from `rkvdec-vdpu381-regs.h`; wired into `vdpu381_coded_fmts[]` in `rkvdec.c`.
- Risks/study notes: private table layout is hardware ABI; `assemble_hw_pps()` relies on PPS ID indexing into a 256-entry array; `config_registers()` hardwires many stride/timeout/address rules, so study it alongside the register header to understand how decoded buffers, COLMV storage, RCBs, CABAC, scaling lists, and RPS are connected.
