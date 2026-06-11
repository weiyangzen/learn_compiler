# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_0.c

Source group: `group-001351-5db2532b0ff9`
Grouped report: `Docs/researches/groups/group-001351-5db2532b0ff9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_0.c`
- Purpose: MMHUB v1.0 VM/GART bring-up for older SOC15 parts. It programs page-table base/start/end, system/AGP apertures, L1/L2 VM state, VMID contexts, invalidation engines, clock/power gating, and MMHUB RAS counter collection.
- Important symbols/config: `mmhub_v1_0_funcs` is the integration surface; `mmhub_v1_0_init()` seeds `adev->vmhub[]` register offsets/distances; `mmhub_v1_0_gart_enable()` is the ordered bring-up sequence; `mmhub_v1_0_init_saw()` conditionally enables SAW context0; `mmhub_v1_0_ras` plus the large `mmhub_v1_0_ras_fields[]` table decode SEC/DED counts.
- Dependencies/integration: uses SOC15 MMHUB register headers/defaults, `adev->gmc`, `adev->vm_manager`, SR-IOV checks, APU-family quirks, DPM power-gating hooks, and generic RAS helpers. It provides the per-generation `amdgpu_mmhub_funcs` expected by generic VM code.
- Risks/study notes: logic is highly order-sensitive and ASIC-quirk-heavy; SR-IOV skips portions of programming; Raven2/Renoir/Green Sardine aperture workaround is embedded here; RAS decoding is table-driven and easy to break with bad register-field mappings.
