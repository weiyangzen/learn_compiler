# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_blit.c

Source group: `group-001825-9fdad38ca333`
Grouped report: `Docs/researches/groups/group-001825-9fdad38ca333_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_blit.c`
- Purpose: CPU-side BO-to-BO blit helpers, including a diff-aware copy mode that computes a changed bounding rectangle.
- Important symbols:
  - diff scanners: macro-generated `vmw_find_first_diff_*()` / `vmw_find_last_diff_*()` and typed fast paths in `vmw_find_first_diff()` / `vmw_find_last_diff()`.
  - copy callbacks: `vmw_memcpy()` and `vmw_diff_memcpy()`.
  - page-wise blit path: `vmw_bo_cpu_blit_line()`, `vmw_bo_cpu_blit()`, `struct vmw_bo_blit_line_data`.
  - imported/external mapping path: `map_external()`, `unmap_external()`, `vmw_external_bo_copy()`.
- Dependencies: vmwgfx BO helpers, TTM page population, dma-buf vmap/vunmap, `drm_prime_sg_to_page_array()`, `kmap_atomic_prot()`, `vmw_diff_cpy`/`drm_rect` from other headers.
- Integration role: low-level copy path for guest memory/surface updates, with optional dirty-rectangle extraction for partial updates.
- Risks:
  - expects caller invariants such as `round_down(n, diff->cpp) == n`; otherwise it warns and skips copy.
  - `vmw_external_bo_copy()` ignores `diff->do_cpy` and marks the whole copied rectangle dirty, so diff precision is lost for external buffers.
  - page mapping/unmapping and SG fallback logic are sensitive to resource sizing and TTM population state.
- Study notes: the main optimization is “find first/last changed region, then copy only that span” per line; the rest of the file is about avoiding full-object vmaps.
