# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_dma_buf.c

Source group: `group-001323-0134e17218b1`
Grouped report: `Docs/researches/groups/group-001323-0134e17218b1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_dma_buf.c`
- Purpose: PRIME / dma-buf export-import implementation for AMDGPU GEM BOs, including attach policy, pin/map/unmap, CPU access handling, import object creation, and VM invalidation on exporter moves.
- Important symbols/config: `amdgpu_dmabuf_ops`; attach path `amdgpu_dma_buf_attach`; pin/map path `amdgpu_dma_buf_pin`, `amdgpu_dma_buf_map`, `amdgpu_dma_buf_unmap`; CPU/vmap helpers `amdgpu_dma_buf_begin_cpu_access`, `amdgpu_dma_buf_vmap`, `amdgpu_dma_buf_vunmap`; export/import entry points `amdgpu_gem_prime_export`, `amdgpu_gem_prime_import`; import-side attach ops `amdgpu_dma_buf_attach_ops`; `amdgpu_dmabuf_is_xgmi_accessible`.
- Dependencies: DRM PRIME/dma-buf APIs, TTM validation/placements, AMDGPU BO and VM code, XGMI hive detection, PCI P2P distance checks, VRAM/MMIO-remap SG table builders, and `amdgpu_display_supported_domains()` for CPU-read migration policy.
- Integration role: this is the driver’s interoperability layer with other devices/processes. It decides whether shared memory stays in VRAM for P2P, falls back to GTT/system paths, and keeps imported AMDGPU BO mappings coherent with VM page tables when the exporter moves the buffer.
- Risks: attachment policy is subtle. GFX12 DCC VRAM explicitly disables P2P, and mixed attachment capabilities can force GTT placement. Move notification walks VM lists and does best-effort locking; failures may leave mappings stale until later repair. Import/export behavior depends on flags like `AMDGPU_GEM_CREATE_VM_ALWAYS_VALID`, `CPU_ACCESS_REQUIRED`, and attachment `peer2peer`.
- Study notes: read this in two passes: first the normal dma-buf lifecycle (`attach`/`pin`/`map`/`begin_cpu_access`), then the AMDGPU-specific coherency path in `amdgpu_dma_buf_move_notify()` and XGMI fast-path logic.
