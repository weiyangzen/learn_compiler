# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_4_0_default.h

Source group: `group-001560-89516873b31e`
Grouped report: `Docs/researches/groups/group-001560-89516873b31e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_4_0_default.h`
Purpose: reset/default-value table for VCE 4.0 registers, grouped by address block (`vce_dec`, `ctl_dec`, `vce_sclk_dec`, `mmsch_dec`, `vce_rb_pg_dec`). Important defaults include `mmVCE_VCPU_CNTL_DEFAULT`, `mmVCE_SOFT_RESET_DEFAULT`, clock-gating defaults, `mmVCE_LMI_CTRL_DEFAULT`, and zero-initialized BAR/ring/context/mailbox registers. Integration role: baseline hardware state reference for init/bring-up or validation; risk is assuming these defaults after firmware or prior boot stages have touched the block.
