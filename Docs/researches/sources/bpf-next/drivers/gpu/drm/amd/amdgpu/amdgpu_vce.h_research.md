# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vce.h

Source group: `group-001331-5709d7636169`
Grouped report: `Docs/researches/groups/group-001331-5709d7636169_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vce.h`
- Purpose: VCE constants, state structs, and exported parser/power/test APIs.
- Important symbols: `AMDGPU_MAX_VCE_HANDLES`, harvest flags, `AMDGPU_VCE_FW_53_45`, `struct amdgpu_vce` with BO/firmware, per-handle `filp` and `img_size`, idle-work mutex, rings, and a scheduler entity.
- Dependency surface: firmware, BO, ring, IRQ, drm_mm node, atomics, and scheduler types.
- Integration role: shared state contract for the VCE implementation and the rest of the amdgpu driver.
- Risks: `img_size` is parser-derived and then reused in relocation math, so corruption there affects address patching; fixed handle count of 16 is a hard policy limit visible to parser and cleanup code.
- Study notes: the header shows VCE as a middle stage between UVD and VCN: multiple rings exist, but state is still mostly monolithic per block rather than per instance.
