# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_mdss.h

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_mdss.h`
- Purpose: central DPU/MDSS type catalog for enums, small shared structs, blend bitfields, geometry limits, and debug masks.
- Important symbols: hardware block enums (`dpu_hw_blk_type`, `dpu_sspp`, `dpu_lm`, `dpu_pingpong`, etc.); stage and plane constants like `PIPES_PER_STAGE`; blend-op bit definitions (`DPU_BLEND_*`); payload structs such as `dpu_hw_fmt_layout`, `dpu_csc_cfg`, `dpu_mdss_color`, `dpu_hw_tear_check`, and `dpu_hw_pp_vsync_info`.
- Dependencies: includes `msm_drv.h` and `disp/mdp_format.h`; many other DPU files depend on these enums matching catalog/register expectations.
- Integration role: this header is the shared ABI inside the DPU driver subtree; it standardizes how blocks are identified and how configuration data is passed around.
- Risks/study notes: enum numeric values matter because several files derive hardware indices from them (`PINGPONG_0`, `SSPP_DMA0`, etc.); accidental renumbering would silently break register programming.
