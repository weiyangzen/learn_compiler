# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cwb.h

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cwb.h`
Defines the CWB mux API: selectable input mode, setup struct, ops table, and lightweight hardware object wrapper. Study notes are mostly about topology: this block is just a mux/control point, so higher-level correctness depends on callers supplying the right pingpong source and tap point.
