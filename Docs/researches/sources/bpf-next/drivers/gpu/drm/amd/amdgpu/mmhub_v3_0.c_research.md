# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0.c

Source group: `group-001351-5db2532b0ff9`
Grouped report: `Docs/researches/groups/group-001351-5db2532b0ff9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0.c`
- Purpose: MMHUB v3.0 backend with VM/GART setup, fault decode helpers, client-ID mapping, framebuffer-base helpers, and simplified clock-gating control.
- Important symbols/config: `mmhub_v3_0_funcs` adds `get_fb_location()` and `get_mc_fb_offset()`; `mmhub_v3_0_vmhub_funcs` supplies invalidate-request generation and fault printing; `mmhub_v3_0_init()` seeds extra hub offsets like `vm_l2_bank_select_reserved_cid2` and `vm_contexts_disable`; client decode uses `mmhub_client_ids_v3_0_0`.
- Dependencies/integration: depends on MMHUB 3.0 register headers, generic `amdgpu_mmhub_init_client_info()`, SR-IOV checks, and the common `adev->vmhub`/`adev->mmhub` structures.
- Risks/study notes: `setup_vmid_config()` uses global `amdgpu_noretry` instead of per-device `adev->gmc.noretry`, unlike several earlier generations; clock-gating support only toggles ATC L2 bits while older DAGB logic is compiled out with `#if 0`, so reported gating coverage is partial by design; there is no RAS implementation in this file.
