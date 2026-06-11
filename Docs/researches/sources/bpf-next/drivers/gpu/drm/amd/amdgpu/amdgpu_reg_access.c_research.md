# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_reg_access.c

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_reg_access.c`
Purpose: centralizes AMDGPU register access across plain MMIO, indirect PCIe-index/data windows, block-specific side channels (`smc`, `uvd_ctx`, `didt`, `gc_cac`, `se_cac`, `audio_endpt`), and SMN base lookup. Important symbols are `amdgpu_reg_access_init`, the `amdgpu_reg_*` wrappers over `adev->reg.*` function pointers, `amdgpu_device_{r,w}reg` and XCC variants, indirect `{r,w}reg{,_ext,64,_64_ext}` helpers, and `amdgpu_device_wait_on_rreg`. Dependencies/integration: heavily uses `adev->rmmio`, `adev->nbio.funcs`, SR-IOV/KIQ/virtual RLCG helpers, `reset_domain->sem`, and tracepoints from `amdgpu_trace.h`; out-of-range MMIO falls back to PCIe indirect access. Risks/study notes: many paths degrade to `dev_err_once` or `0` if function hooks are unset, extended indirect helpers must clear high index bits correctly, wait loops busy-spin with `udelay(1)`, and the visible warning format string in `amdgpu_device_wait_on_rreg` looks suspicious (`0x%08xn`).
