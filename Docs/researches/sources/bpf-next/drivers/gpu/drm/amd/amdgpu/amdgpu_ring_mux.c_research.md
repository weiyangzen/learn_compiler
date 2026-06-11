# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ring_mux.c

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ring_mux.c`
Purpose: multiplexes multiple software GFX rings onto one real hardware ring and supports low-priority resubmission after mid-command buffer preemption (MCBP). Important symbols are `amdgpu_ring_mux_init/fini`, `amdgpu_ring_mux_add_sw_ring`, `amdgpu_ring_mux_{set,get}_{wptr,rptr}`, `amdgpu_ring_mux_start_ib/end_ib`, `amdgpu_ring_mux_ib_mark_offset`, `amdgpu_mcbp_handle_trailing_fence_irq`, and the sw-ring wrappers (`amdgpu_sw_ring_*`). Dependencies/integration: uses `amdgpu_ring` helpers to copy packets from software rings into the real ring, tracks per-IB metadata in `amdgpu_mux_chunk` slab objects, relies on fence seqnos and trailing-fence IRQs, and schedules timer-based fallback resubmits. Risks/study notes: correctness depends on subtle pointer translation between software and hardware rings, low-priority resubmission mutates packet metadata offsets in place, and global `amdgpu_mux_chunk_slab` lifetime is shared across mux instances in this file.
