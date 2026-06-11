# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fence.c

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_fence.c`
- Purpose: core AMDGPU fence implementation for rings, including emission, signaling, fallback polling, teardown, debugfs, and queue-reset reemit support.
- Important symbols/config: `amdgpu_fence_emit()` creates a `dma_fence`, emits a hardware fence packet, stores it in the ring fence slot array, and pairs it with runtime-PM refs. `amdgpu_fence_process()` reads the hardware fence value, advances `last_seq`, signals completed fences, and drops those PM refs.
- Ring driver lifecycle: `amdgpu_fence_driver_init_ring()` allocates the ring fence array and timer; `start_ring()` binds CPU/GPU fence storage and IRQ metadata; `hw_init()/hw_fini()/sw_fini()` enable IRQs, flush/force-complete on shutdown, and destroy schedulers/fence arrays.
- Timeout/reset handling: fallback timer logs if interrupts failed; `amdgpu_fence_driver_set_error()` and `force_completion()` mark unsignaled fences failed. Queue-reset helpers `amdgpu_ring_backup_unprocessed_commands()` and `amdgpu_ring_set_fence_errors_and_reemit()` preserve non-guilty IB data and rewrite ring contents after reset.
- Debugfs/integration: exposes `amdgpu_fence_info` and `amdgpu_gpu_recover`; the latter schedules `reset_work` that forces a full GPU reset request.
- Risks/study notes: fence slot management is sequence-mask based and relies on single-threaded ring emission assumptions. Runtime PM correctness depends on every emitted fence eventually being signaled or force-completed. Reemit/reset code is intricate and tied to IB backup metadata (`ib_wptr`, `ib_dw_size`, skip offsets).
