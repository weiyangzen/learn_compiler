# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_ctl.h

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_ctl.h`
Declares the CTL hardware API and state container: `dpu_hw_intf_cfg`, `dpu_hw_stage_cfg`, the large `dpu_hw_ctl_ops` vtable, and cached pending-flush fields inside `struct dpu_hw_ctl`. This is the central contract between encoder logic and CTL register code; study it alongside `dpu_hw_ctl.c` because most encoder paths interact only through these ops, not by touching CTL registers directly.
