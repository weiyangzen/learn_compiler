# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu383-hevc.c

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-vdpu383-hevc.c`
- Purpose: VDPU383-specific HEVC backend that assembles one large SPS/PPS/POC/tile packet, validates controls, programs registers, and starts decode via the VDPU383 link block.
- Important symbols: `struct rkvdec_hevc_sps_pps` merges SPS, PPS, PPS extensions, MVC/POC, valid-bit, and tile information; helpers `set_column_row()`, `set_pps_ref_pic_poc()`, `rkvdec_hevc_validate_sps()`; ops are `rkvdec_vdpu383_hevc_fmt_ops`.
- Dependencies/integration: uses HEVC common tile/scaling/RPS helpers, `rkvdec-rcb.h`, and `rkvdec-vdpu383-regs.h`; chosen by `vdpu383_coded_fmts[]` in the core driver.
- Risks/study notes: unlike VDPU381, missing long/short-term SPS RPS controls are treated as fatal because the comment says VDPU383 can hit IOMMU page faults otherwise; reference programming and validity bits are explicitly limited to 15 DPB entries (`ARRAY_SIZE(...)-1`, `ref_is_valid:15`), so hardware capacity differs from generic 16-entry DPB views.
