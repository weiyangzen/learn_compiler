# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v2_0.c

Source group: `group-001351-5db2532b0ff9`
Grouped report: `Docs/researches/groups/group-001351-5db2532b0ff9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v2_0.c`
- Purpose: MMHUB v2.0 family support for Navi1x/Sienna Cichlid/Beige Goby. It sets up VM/GART, exposes MMU invalidate/fault-decoding helpers, maps UTCL2 client IDs for fault logs, and manages version-specific clock gating.
- Important symbols/config: `mmhub_v2_0_vmhub_funcs` provides `get_invalidate_req()` and human-readable fault printing; `mmhub_v2_0_init_client_info()` selects sparse client-ID tables by MMHUB IP version; `mmhub_v2_0_setup_vmid_config()` stores `hub->vm_cntx_cntl`; several register writes use `_RLC` variants, reflecting firmware-mediated access.
- Dependencies/integration: tied to MMHUB 2.0 and GC 10.1 register headers, `amdgpu_mmhub_init_client_info()`, IP-version probing, SOC15 common helpers, and generic VM hub code consuming `hub->vmhub_funcs`.
- Risks/study notes: mixed direct vs `_RLC` register access makes privilege/path assumptions important; client tables are sparse, so unmapped CIDs will log as unknown; this file exports no RAS hooks and no `get_fb_location()` callback, so that behavior must come from other generation plumbing.
