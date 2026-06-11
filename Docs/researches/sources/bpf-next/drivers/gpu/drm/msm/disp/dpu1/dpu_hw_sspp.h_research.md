# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_sspp.h

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_sspp.h`
- Purpose: SSPP public types, flags, per-pipe ops, and shared inline helpers.
- Important symbols: format/rotation flags like `DPU_SSPP_FLIP_LR`, `DPU_SSPP_ROT_90`, `DPU_SSPP_SOLID_FILL`; multirect enums; `struct dpu_hw_pixel_ext`, `dpu_sw_pipe_cfg`, `dpu_sw_pipe`; `struct dpu_hw_sspp_ops`; inline `dpu_hw_setup_rects_impl()`.
- Dependencies: catalog, MDSS shared types, utility layer, and `dpu_formats.h`.
- Integration role: the header used by plane code to describe software pipes and by backend implementations to expose programmable capabilities.
- Risks/study notes: `PIPES_PER_PLANE` comes indirectly from `dpu_hw_mdss.h`, so plane/SSPP logic assumes the same fixed topology; API exposes many optional ops that are feature-dependent.
