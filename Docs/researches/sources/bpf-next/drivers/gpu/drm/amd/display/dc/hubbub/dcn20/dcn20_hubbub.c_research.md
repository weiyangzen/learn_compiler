# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn20/dcn20_hubbub.c

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn20/dcn20_hubbub.c`
- Purpose: DCN2 HUBBUB adds VM context initialization, updated DCHUB system aperture programming, enhanced DCC rules, ref-clock querying, and richer state reads.
- Important symbols: `hubbub2_init_vm_ctx` and `hubbub2_init_dchub_sys_ctx` program VMID/page-table state; `hubbub2_get_dchub_ref_freq` derives DCHUB ref clock from global timer divider; `hubbub2_program_watermarks` reuses DCN1 helpers but has a pstate-support transition exception.
- Dependencies: depends on `dcn20_vmid`, `clk_mgr`, VM fault/status registers, and DCN1 watermark/self-refresh helpers.
- Integration role: evolution of HUBBUB for DCN2-class ASICs, especially around GPUVM and system aperture control.
- Risks/study notes: `hubbub2_read_state` appears to assign `DCN_VM_FAULT_ADDR_LSB` into `vm_fault_addr_msb`, which looks like a copy/paste bug; duplicate macro definitions (`REG`, `CTX`, `FN`) are harmless but noisy.
