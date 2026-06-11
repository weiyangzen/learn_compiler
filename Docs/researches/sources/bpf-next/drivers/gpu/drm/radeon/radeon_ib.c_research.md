# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_ib.c

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_ib.c`
- Purpose: GPU indirect buffer lifecycle management: allocate suballocated IB memory, schedule IBs on rings, and maintain the shared IB pool.
- Important symbols/configuration: `radeon_ib_get` allocates from `rdev->ring_tmp_bo`; VM-backed IBs use `RADEON_VA_IB_OFFSET`; `radeon_ib_schedule` locks the ring, syncs fences/VM state, optionally emits a SI-era `const_ib`, then emits a fence; `radeon_ib_pool_init/fini` own the `radeon_sa_manager`.
- Dependencies/integration/risk notes: depends on ring, fence, sync, VM, and suballocator APIs (`radeon_ring_*`, `radeon_sync_*`, `radeon_vm_*`, `radeon_sa_bo_*`). Pool memory policy changes at `CHIP_BONAIRE` (WC GTT vs cacheable GTT earlier). Failure on GFX ring test in `radeon_ib_ring_tests` disables acceleration globally; other ring failures degrade features but continue.
