# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys_wb.c

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys_wb.c`
Implements writeback physical encoder handling for WB_DONE IRQs, QoS/OT/CDP setup, framebuffer/job preparation, CDM/CWB hookup, and CTL flush programming for writeback commits. Important symbols are `dpu_encoder_phys_wb_prepare_wb_job()`, `dpu_encoder_phys_wb_setup_*()` helpers, WB IRQ refcounting, and timeout promotion to `DPU_ENC_ERR_NEEDS_HW_RESET`; risks are job/null validation, legacy reset being explicitly unimplemented for pre-5.0 targets, and correctness of plane-address swapping for planar chroma formats.
