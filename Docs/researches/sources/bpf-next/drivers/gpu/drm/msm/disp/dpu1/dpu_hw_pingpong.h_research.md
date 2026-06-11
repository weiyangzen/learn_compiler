# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_pingpong.h

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_pingpong.h`
- Purpose: pingpong public API and dither configuration definitions.
- Important symbols: `struct dpu_hw_dither_cfg` holds bitdepths, temporal enable, and a 16-entry matrix; `struct dpu_hw_pingpong_ops` includes tear-check, autorefresh, dither, and DSC hooks; `struct dpu_hw_pingpong` carries optional `merge_3d` linkage.
- Dependencies: catalog, MDSS shared types, and util types.
- Integration role: common contract used by encoder/CRTC code to control per-pingpong panel timing behavior.
- Risks/study notes: many ops are optional by hardware generation; `merge_3d` association is stored but not configured here.
