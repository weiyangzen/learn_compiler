# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_merge3d.h

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_merge3d.h`
- Purpose: interface/header for merge-3d hardware contexts.
- Important symbols: `struct dpu_hw_merge_3d_ops` currently exposes only `setup_3d_mode`; `struct dpu_hw_merge_3d` holds base block, reg map, catalog pointer, and ops.
- Dependencies: relies on catalog, MDSS enums, and utility types.
- Integration role: thin type boundary used by pingpong or higher composition code when a merge-3d block is attached.
- Risks/study notes: very small surface area suggests most behavior is hardwired or handled elsewhere; future feature growth would likely expand this ops table.
