# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_lsdma.c

Source group: `group-001326-8a67abdea769`
Grouped report: `Docs/researches/groups/group-001326-8a67abdea769_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_lsdma.c`
Provides generic large-size DMA helper loops around hardware-specific LSDMA ops. `amdgpu_lsdma_copy_mem()` and `amdgpu_lsdma_fill_mem()` split operations into chunks no larger than `0x2000000`, while `amdgpu_lsdma_wait_for()` polls a register until masked equality or timeout.

It depends on `adev->lsdma.funcs` being populated by ASIC-specific code. Integration role is a thin common wrapper that normalizes size limits and timeout behavior. Risk/study note: there is no null-check for `adev->lsdma.funcs`, so callers rely on correct earlier setup.
