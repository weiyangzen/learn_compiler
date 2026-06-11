# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gart.h

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gart.h`
- Purpose: GART constants, state struct, and function declarations.
- Important symbols/config: defines GPU page geometry (`AMDGPU_GPU_PAGE_SIZE`, shift/mask/alignment) and `AMDGPU_GPU_PAGES_IN_CPU_PAGE`. `struct amdgpu_gart` stores the backing BO, CPU pointer to the table, page counts, table size, and default PTE flags.
- Integration role: shared contract for GART setup, mapping, and teardown routines.
- Risks/study notes: callers must respect the distinction between CPU pages and GPU pages when passing `pages` counts and offsets.
