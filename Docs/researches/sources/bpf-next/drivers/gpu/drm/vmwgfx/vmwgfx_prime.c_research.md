# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_prime.c

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_prime.c`
- Purpose: dma-buf/PRIME interop glue for vmwgfx handles and BOs.
- Important symbols: `vmw_prime_dmabuf_ops` leaves attach/map/unmap mostly unimplemented (`-ENOSYS`), indicating vmwgfx does not provide general exporter/importer scatterlist support here.
- Handle conversion: `vmw_prime_fd_to_handle()` tries TTM PRIME first, then GEM PRIME fallback; `vmw_prime_handle_to_fd()` chooses between TTM PRIME and GEM PRIME based on handle range, BO type, and whether a surface handle aliases the BO.
- Dependencies/integration: relies on TTM object files, vmwgfx user-BO lookup, surface-handle lookup helpers, and generic DRM PRIME helpers.
- Risks/study notes: PRIME support is partial by design; handle-vs-surface resolution logic is vmwgfx-specific and important for userspace compatibility with surface-backed buffers.
