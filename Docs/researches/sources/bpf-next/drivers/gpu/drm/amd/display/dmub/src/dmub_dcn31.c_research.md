# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c

Source group: `group-001448-d09fea3756f6`
Grouped report: `Docs/researches/groups/group-001448-d09fea3756f6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`
Purpose: fuller DCN3.1 hardware backend with new register-table type, reset flow, mailbox/outbox setup, GPINT handling, boot options, capability checks, and diagnostics. Important symbols include `dmub_srv_dcn31_regs`, `REG_OFFSET_EXP`, `dmub_dcn31_reset()`, `dmub_dcn31_get_gpint_dataout()`, `dmub_dcn31_enable_dmub_boot_options()`, `dmub_dcn31_is_psrsu_supported()`, and `dmub_dcn31_should_detect()`. Dependencies are `dmub_srv.h`, `dmub_reg.h`, `dmub_dcn31.h`, DCN3.1.2/yellow_carp headers, and register macros; integration role is a newer-generation backend with expanded boot-option programming and more explicit interrupt/diagnostic support. Risks/study notes: reset has long microsecond polling loops and waits for PWAIT status, `setup_windows()` deliberately ignores `cw2`, boot-option bit packing is ABI-sensitive, and `is_hw_init()` requires both `DMCUB_ENABLE` and `scratch0.dal_fw`, which is stricter than the DCN2.0 path.
