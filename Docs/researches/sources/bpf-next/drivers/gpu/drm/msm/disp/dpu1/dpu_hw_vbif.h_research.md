# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_vbif.h

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_vbif.h`
- Purpose: VBIF public ops and context types.
- Important symbols: `struct dpu_hw_vbif_ops` exposes limit, halt, QoS remap, memtype, error clear, and write-gather control; `struct dpu_hw_vbif` stores only register map, catalog pointer, and ops.
- Dependencies: catalog, MDSS shared types, util layer.
- Integration role: narrow contract used by higher VBIF management code and KMS init.
- Risks/study notes: no base `dpu_hw_blk` wrapper here, unlike many other blocks; that suggests VBIF is managed more as a singleton service than a generic sub-block.
