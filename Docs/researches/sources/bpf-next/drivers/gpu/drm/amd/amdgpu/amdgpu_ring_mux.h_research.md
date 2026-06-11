# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ring_mux.h

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ring_mux.h`
Purpose: declares the ring-mux data structures used to virtualize multiple software rings over one hardware ring. Important symbols are `struct amdgpu_mux_entry`, `enum amdgpu_ring_mux_offset_type`, `enum ib_complete_status`, `struct amdgpu_ring_mux`, `struct amdgpu_mux_chunk`, and the mux/sw-ring function prototypes. Integration role: this is the data model behind `adev->gfx.muxer`, carrying copy-pointer state, chunk lists, resubmit timers, and trailing-fence state across submissions. Study note: field comments are useful here; `start_ptr_in_hw_ring`, `end_ptr_in_hw_ring`, `sw_cptr`, and per-chunk `{cntl,de,ce}_offset` are the core state to trace when reading the `.c` logic.
