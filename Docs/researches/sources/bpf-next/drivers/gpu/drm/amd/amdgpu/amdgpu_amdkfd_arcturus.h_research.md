# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.h

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.h`
- Purpose: declaration header for Arcturus SDMA queue operations.
- Important symbols/configuration: prototypes for `kgd_arcturus_hqd_sdma_load`, `...dump`, `...is_occupied`, `...destroy`.
- Dependencies/integration: lets other backends, including Aldebaran, reuse the Arcturus SDMA implementation.
- Risks/study notes: like the other small headers here, it has no visible guard/include context and assumes kernel types are already in scope.
