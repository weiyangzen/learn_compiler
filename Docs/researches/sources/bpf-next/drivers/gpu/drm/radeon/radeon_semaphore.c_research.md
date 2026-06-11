# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_semaphore.c

Source group: `group-001792-ab09d1815d36`
Grouped report: `Docs/researches/groups/group-001792-ab09d1815d36_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_semaphore.c`
Builds GPU semaphores from 8-byte SA allocations: `radeon_semaphore_create` allocates backing storage, `radeon_semaphore_emit_signal`/`emit_wait` push ASIC-specific semaphore packets, and `radeon_semaphore_free` releases storage. It depends on the SA manager (`rdev->ring_tmp_bo`), ring objects, fence-aware deferred freeing, and tracepoints from `radeon_trace.h`.

The file also updates per-ring debug fields (`last_semaphore_signal_addr`, `last_semaphore_wait_addr`) and tracks waiter count for sanity checking. Main risk is protocol imbalance: freeing with `waiters > 0` logs “hardware lockup imminent”, so callers must pair waits and signals correctly across rings.
