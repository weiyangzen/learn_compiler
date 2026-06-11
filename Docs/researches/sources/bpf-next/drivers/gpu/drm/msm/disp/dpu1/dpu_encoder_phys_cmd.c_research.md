# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys_cmd.c

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys_cmd.c`
Implements command-mode physical encoder behavior around TE/vblank, pingpong-done, CTL_START, and underrun IRQs, with tight coupling to `dpu_core_irq`, `dpu_hw_intf`, `dpu_hw_pingpong`, and `dpu_hw_ctl`. Important flow is `atomic_mode_set` populating IRQ indices, `_dpu_encoder_phys_cmd_update_intf_cfg()` programming CTL/interface state, `prepare_for_kickoff()` waiting for prior tx completion and disabling autorefresh, and timeout handlers escalating to `DPU_ENC_ERR_NEEDS_HW_RESET`; study the master-only vblank registration, `has_intf_te` split by core version, and refcounted IRQ enable/disable for race risks.
