# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_util.h

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_util.h`
- Purpose: declarations and shared data structures for hardware helpers.
- Important symbols: `struct dpu_hw_blk_reg_map`, opaque `dpu_hw_blk`, scaler/detail-enhancer config structs, DRM-facing scaler/pixel-ext structs, `dpu_hw_qos_cfg`, register access macros `DPU_REG_WRITE/READ`, MISR constants, watchdog load macro, and exported CSC preset symbols.
- Dependencies: includes IO, slab, MDSS shared types, and catalog types.
- Integration role: this is the helper ABI between most DPU hardware block implementations.
- Risks/study notes: many structs here are effectively internal ABI across the DPU subtree; field layout changes would ripple through plane, SSPP, and scaler setup code.
