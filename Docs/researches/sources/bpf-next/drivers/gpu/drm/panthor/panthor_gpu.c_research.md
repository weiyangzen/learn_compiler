# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_gpu.c

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_gpu.c`
- Purpose: manages the GPU hardware block proper: IRQs, faults, cache flushes, soft reset, and L2 power transitions.
- Important symbols: `struct panthor_gpu` holds IRQ state, pending request bitmap/waitqueue, and cache-flush mutex; `panthor_gpu_irq_handler()` clears IRQs, traces power changes, logs faults, and wakes request waiters; `panthor_gpu_flush_caches()` serializes flush commands and waits on `GPU_IRQ_CLEAN_CACHES_COMPLETED`; `panthor_gpu_soft_reset()` waits for `GPU_IRQ_RESET_COMPLETED`; `panthor_gpu_suspend/resume()` coordinate IRQ state and L2 handling.
- Dependencies/integration: relies on hardware ops/wrappers from `panthor_device.h` and register definitions from `panthor_regs.h`; reset and FW/PM code call into these helpers or their hardware-op wrappers.
- Risks/study notes: pending request bookkeeping is shared between IRQ and wait paths; timeout handling sometimes checks raw IRQ state to distinguish missed wakeups from true timeouts; cache-flush failure schedules a full device reset.
