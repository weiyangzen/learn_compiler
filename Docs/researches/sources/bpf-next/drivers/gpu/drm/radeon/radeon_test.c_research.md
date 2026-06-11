# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_test.c

Source group: `group-001792-ab09d1815d36`
Grouped report: `Docs/researches/groups/group-001792-ab09d1815d36_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_test.c`
Contains built-in validation paths for GPU copy engines and cross-ring synchronization. `radeon_do_test_moves` stress-tests GTT<->VRAM copies via DMA or BLIT rings, while `radeon_test_ring_sync`, `radeon_test_ring_sync2`, and `radeon_test_syncing` verify semaphore ordering across 2- and 3-ring combinations.

Dependencies span BO creation/pinning/mapping, copy helpers (`radeon_copy_dma`, `radeon_copy_blit`), fence waits, and UVD/VCE dummy create/destroy messages for non-graphics rings. Study notes: test data uses pointer values as patterns, loops walk the full GTT aperture in 1 MiB chunks, and some sync pairs are explicitly disallowed (`VCE2 -> VCE1`).
