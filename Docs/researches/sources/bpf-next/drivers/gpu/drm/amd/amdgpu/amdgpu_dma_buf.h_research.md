# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_dma_buf.h

Source group: `group-001323-0134e17218b1`
Grouped report: `Docs/researches/groups/group-001323-0134e17218b1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_dma_buf.h`
- Purpose: dma-buf/PRIME public declarations for AMDGPU.
- Important symbols/config: prototypes for `amdgpu_gem_prime_export`, `amdgpu_gem_prime_import`, `amdgpu_dmabuf_is_xgmi_accessible`, and exported `amdgpu_dmabuf_ops`.
- Dependencies: `drm/drm_gem.h` and AMDGPU BO/device types from surrounding headers.
- Integration role: lets other AMDGPU compilation units wire PRIME hooks into the DRM driver and query XGMI accessibility.
- Risks: none beyond being a thin declaration surface.
- Study notes: use this header as the index into the fuller dma-buf implementation in the `.c` file.
