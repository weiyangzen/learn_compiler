# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_prime.h

Source group: `group-001791-72c1032e78a0`
Grouped report: `Docs/researches/groups/group-001791-72c1032e78a0_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_prime.h`
Purpose: private header declaring Radeon PRIME helper entrypoints.

Important symbols/configuration:
- Declares export/import, SG-table conversion, pin/unpin, and vmap/vunmap helpers:
  `radeon_gem_prime_export`, `radeon_gem_prime_get_sg_table`, `radeon_gem_prime_pin`, `radeon_gem_prime_unpin`, `radeon_gem_prime_vmap`, `radeon_gem_prime_vunmap`, `radeon_gem_prime_import_sg_table`.

Dependencies:
- Depends on DRM GEM, dma-buf attachment, and scatterlist types being available to includers.

Integration role:
- Serves as the internal contract for wiring Radeon into DRM PRIME support.

Risks:
- `vmap`/`vunmap` are declared here but not implemented in the provided `.c`, so their definitions live elsewhere; this header alone is not enough to understand the full PRIME surface.

Study notes:
- The header makes clear that PRIME support spans more than import/export; CPU mappings are part of the contract too.
