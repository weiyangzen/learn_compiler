# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik.h

Source group: `group-001334-3942479ac4b8`
Grouped report: `Docs/researches/groups/group-001334-3942479ac4b8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/cik.h`
- Purpose: small public interface for CIK-wide helpers.
- Important symbols/configuration: `CIK_FLUSH_GPU_TLB_NUM_WREG` is consumed by ring frame-size calculations; exports `cik_srbm_select`, `cik_set_ip_blocks`, and `legacy_doorbell_index_init`.
- Dependencies: uses `struct amdgpu_device`.
- Integration role: shared declarations for other CIK source files, especially SDMA and common setup.
- Risks: the constant is ABI-relevant for ring packet budgeting; mismatches with emit code would cause ring overflow/accounting bugs.
- Study notes: treat this as the cross-file glue header, not a full hardware-definition header.
