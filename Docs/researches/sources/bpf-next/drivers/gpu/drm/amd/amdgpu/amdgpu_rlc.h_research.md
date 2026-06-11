# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_rlc.h

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_rlc.h`
Purpose: defines RLC firmware IDs, TOC layouts, RLC operation hooks, register-access scratch control, and the main `struct amdgpu_rlc` state container. Important symbols are the `FIRMWARE_ID`/`SOC21_FIRMWARE_ID`/`SOC24_FIRMWARE_ID` enums, `RLC_TABLE_OF_CONTENT{,_V2}`, `struct amdgpu_rlc_funcs`, `struct amdgpu_rlcg_reg_access_ctrl`, and `struct amdgpu_rlc`. Integration role: this header exposes both firmware-parsing state and runtime control points used by GFX, power-gating, register-access, and PSP-loading code. Study note: `struct amdgpu_rlc` mixes BO pointers, firmware payload slices, safe-mode state, and indirect-register access metadata; it is worth separating those roles mentally when tracing users.
