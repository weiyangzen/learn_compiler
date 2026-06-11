# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c

Source group: `group-001351-5db2532b0ff9`
Grouped report: `Docs/researches/groups/group-001351-5db2532b0ff9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c`
- Purpose: MMHUB v1.7 implementation with expanded VM/GART handling, `pdb0_bo` support, SDMA snoop override programming, clock gating, and richer MMHUB RAS/error-status handling.
- Important symbols/config: `mmhub_v1_7_gart_enable()` sequences aperture/TLB/cache/snoop setup; `mmhub_v1_7_setup_vmid_config()` enables retry faults for VMIDs; `mmhub_v1_7_query_ras_error_count()` and `mmhub_v1_7_query_ras_error_status()` cover both EDC counters and EA error-status registers; `mmhub_v1_7_funcs`/`mmhub_v1_7_ras` are the exported integration objects.
- Dependencies/integration: depends on MMHUB 1.7 register headers, `adev->gmc.pdb0_bo`, XGMI CPU connectivity for `VM_L2_CNTL4`, generic RAS helpers, and common VM hub state in `adev->vmhub`.
- Risks/study notes: the RAS metadata tables are large and hand-maintained; visible copy/paste hazards exist in the table definitions (for example, some `MMEA2` entries reference `MMEA0_*` field macros), so this file deserves careful validation when touched; many paths hardcode context count/ranges and assume stable register layouts.
