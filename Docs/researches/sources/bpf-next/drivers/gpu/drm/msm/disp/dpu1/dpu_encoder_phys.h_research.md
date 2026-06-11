# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys.h

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys.h`
Defines the common physical-encoder contract for DPU display outputs: split-role and enable-state enums, IRQ slots, the `dpu_encoder_phys_ops` vtable, base `struct dpu_encoder_phys`, and WB/CMD subclasses plus init/wait helper prototypes. Key integration points are cached mode state, CTL/INTF/PINGPONG/WB/CDM hardware handles, IRQ bookkeeping (`pending_kickoff_cnt`, `pending_ctlstart_cnt`, waitqueues), and helpers like `dpu_encoder_phys_inc_pending()` and `dpu_encoder_helper_get_3d_blend_mode()`; risk centers on async state transitions and master/slave mode assumptions, especially around `DPU_ENC_ERR_NEEDS_HW_RESET` and split-panel behavior.
