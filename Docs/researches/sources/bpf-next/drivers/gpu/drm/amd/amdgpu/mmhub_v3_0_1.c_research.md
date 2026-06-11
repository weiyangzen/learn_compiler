# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_1.c

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_1.c`
Purpose: MMHUB v3.0.1 backend for AMDGPU VM/GART bring-up, fault policy, invalidation, and MMHUB clock-gating. Important symbols: `mmhub_client_ids_v3_0_1` maps UTCL2 client IDs; `mmhub_v3_0_1_get_invalidate_req()` builds invalidate packets; the `init_*` helpers program GART aperture, system aperture, TLB, and L2 cache; `mmhub_v3_0_1_setup_vmid_config()` enables VMIDs 1..15 with per-fault defaults; `mmhub_v3_0_1_funcs` exports the versioned ops table. Dependencies: `amdgpu_device`, `amdgpu_vmhub`, SOC15 `RREG32/WREG32` register accessors, MMHUB register offset/mask headers, and global `amdgpu_noretry`. Integration role: chip-specific implementation plugged into generic MMHUB dispatch. Risks: hard-coded register defaults and fragment/bank selections are silicon-specific; SR-IOV comment says some regs should be host-programmed, but this variant still writes them; `hub->vm_cntx_cntl` stores the last loop iteration’s context template, not a separately constructed canonical value. Study notes: compare with v3.0.2 and later files to see SR-IOV guards and evolving fault/invalidation behavior.
