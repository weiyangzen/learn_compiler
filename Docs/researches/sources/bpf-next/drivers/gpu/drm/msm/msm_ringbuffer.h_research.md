# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_ringbuffer.h

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_ringbuffer.h`
- Purpose: ringbuffer data structures, memptr layout, and a minimal command emission helper.
- Important structures: `struct msm_rbmemptrs` is the shared memory block written/read by CPU and GPU, including `rptr`, fence values, optional BV fields, submit stats, and TTBR/context fields; `struct msm_ringbuffer` holds scheduler state, ring BO pointers, in-flight submits list, fence context, hangcheck progress data, and preemption bookkeeping.
- Macros: `rbmemptr()` / `rbmemptr_stats()` compute GPU addresses of memptr fields; constants define ring size and submit stat slots.
- Helper: `OUT_RING()` writes one dword into the CPU-side ring shadow and wraps at the ring end.
- Integration role: shared contract for backend GPU code, submit/retire logic, hangcheck, and statistics collection.
- Study notes: comments document that `submits` only tracks jobs already written into hardware, not everything queued in DRM scheduler.
