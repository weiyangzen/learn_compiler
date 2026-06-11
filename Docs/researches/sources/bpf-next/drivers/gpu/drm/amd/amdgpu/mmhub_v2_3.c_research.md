# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c

Source group: `group-001351-5db2532b0ff9`
Grouped report: `Docs/researches/groups/group-001351-5db2532b0ff9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c`
- Purpose: MMHUB v2.3 support, apparently for Van Gogh-class hardware. It provides VM/GART programming, UTCL2 fault decode helpers, client-ID mapping, and clock-gating/light-sleep control through CGTT registers.
- Important symbols/config: `mmhub_v2_3_vmhub_funcs` adds invalidate-request generation and fault printing; `mmhub_client_ids_vangogh` is the CID decode table; `mmhub_v2_3_update_medium_grain_clock_gating()` and `_light_sleep()` manipulate ATC/DAGB CGTT state instead of older misc CG bits.
- Dependencies/integration: depends on MMHUB 2.3 register headers, `amdgpu_mmhub_init_client_info()`, common VM hub state, and SR-IOV checks in `gart_enable()`.
- Risks/study notes: no RAS handling in this file; the client-ID table is still sparse; several ranges are hardcoded (`0..14` contexts, `18` invalidation engines), so portability within the generation depends on matching register-model assumptions.
