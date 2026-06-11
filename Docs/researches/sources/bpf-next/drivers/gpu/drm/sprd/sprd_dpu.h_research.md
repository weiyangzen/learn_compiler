# Research: sources/bpf-next/drivers/gpu/drm/sprd/sprd_dpu.h

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/sprd/sprd_dpu.h`
Purpose: internal DPU ABI. It defines `dpu_context`, `sprd_dpu`, interface-type enums, register helpers like `dpu_reg_set()` and `layer_reg_wr()`, and `sprd_dpu_run/stop()` prototypes; integration role is shared state/control between DPU code and the broader Sprd DRM stack. Study note: the waitqueue/event flags here are the state machine foundation for update/stop synchronization.
