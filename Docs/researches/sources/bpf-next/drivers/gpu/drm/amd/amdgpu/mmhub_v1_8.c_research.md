# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c

Source group: `group-001351-5db2532b0ff9`
Grouped report: `Docs/researches/groups/group-001351-5db2532b0ff9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`
- Purpose: MMHUB v1.8 for multi-instance/AID-based devices. It programs VM state across all MMHUB instances, handles SR-IOV PSP-mediated L1-TLB writes, and implements per-instance RAS plus ACA binding.
- Important symbols/config: `for_each_inst(i, adev->aid_mask)` drives most hardware programming; `mmhub_v1_8_funcs` exports the VM/GART hooks; `mmhub_v1_8_ras` adds `ras_late_init`; `mmhub_v1_8_ce_reg_list`/`ue_reg_list` and `mmhub_v1_8_ras_memory_list` feed generic per-instance RAS helpers; ACA parsing is handled by `mmhub_v1_8_aca_bank_ops`.
- Dependencies/integration: depends on `amdgpu_psp` for indirect register programming, `amdgpu_ras_*`/ACA helpers, SMUIO socket/die identification, `aid_mask` instance enumeration, and MMHUB 1.8 register headers.
- Risks/study notes: `set_clockgating()`/`get_clockgating()` are stubs, so clock-gating state is effectively unreported here; per-instance loops make `aid_mask` correctness critical; SR-IOV and `pdb0_bo` branches materially change what is programmed; RAS late-init has another lifecycle dependency via ACA registration.
