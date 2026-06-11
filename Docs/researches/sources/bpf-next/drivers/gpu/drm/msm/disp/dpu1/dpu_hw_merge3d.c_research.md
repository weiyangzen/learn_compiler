# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_merge3d.c

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_merge3d.c`
- Purpose: minimal driver for merge-3d block setup and allocation.
- Important symbols: `dpu_hw_merge_3d_setup_3d_mode()` disables both `MERGE_3D_MODE` and `MERGE_3D_MUX` for `BLEND_3D_NONE`, otherwise enables mode bit 0 and encodes `(mode_3d - 1) << 1`.
- Dependencies: catalog entry `dpu_merge_3d_cfg`, register helpers, and `enum dpu_3d_blend_mode` from `dpu_hw_mdss.h`.
- Integration role: exposes one operation through `_setup_merge_3d_ops()` and returns a devres-managed context from `dpu_hw_merge_3d_init()`.
- Risks/study notes: the enable path writes only `MERGE_3D_MODE`, not `MERGE_3D_MUX`; either mux defaults are assumed or configuration is incomplete elsewhere.
