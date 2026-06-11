# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dsc.h

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dsc.h`
Defines the generic DSC hardware object and vtable plus topology mode flags (`SPLIT_PANEL`, `MULTIPLEX`, `VIDEO`). Integration role is to abstract per-version DSC register layouts while keeping higher layers on one API; notable study point is that both `dpu_hw_dsc_init()` and `dpu_hw_dsc_init_1_2()` implement this same contract.
