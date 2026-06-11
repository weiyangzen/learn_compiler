# Research: sources/bpf-next/drivers/gpu/drm/amd/include/v10_structs.h

Source group: `group-001577-457f86c7b7a1`
Grouped report: `Docs/researches/groups/group-001577-457f86c7b7a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/v10_structs.h`
- Purpose: hardware/firmware layout definitions for GFX10-era MQDs and preemption metadata. These structs model exact register-image blobs rather than abstract software objects.
- Important symbols/configuration:
  - `struct v10_gfx_mqd`: 512-dword graphics MQD image with explicit offset comments; only some fields are named, most are preserved `reserved_*` slots to keep register offsets stable.
  - `struct v10_sdma_mqd`: SDMA queue descriptor with RB/IB pointers, doorbell, CSA, preempt, mid-command state, plus driver-tracked `sdma_engine_id`/`sdma_queue_id`.
  - `struct v10_compute_mqd`: compute HQD/MQD state including program resources, thread management, queue pointers, EOP/context-save state, IQ timer packet shadow, and doorbell IDs.
  - `struct v10_ce_ib_state`, `struct v10_de_ib_state`, `struct v10_gfx_meta_data`: preemption/context-switch metadata; comments call out alignment expectations and total size (`4K Bytes`).
- Dependencies:
  - Only `uint32_t` and ordinary C struct layout.
  - Heavy dependence on compiler preserving declaration order and natural 32-bit packing.
- Integration role:
  - These structs are almost certainly written to GPU-visible memory, read back from hardware, or used to snapshot/restore queue state.
  - Offset comments make them suitable for low-level firmware, context-switch, and debug tooling coordination.
- Risks:
  - Layout correctness is everything; inserting, reordering, or retyping fields would break the ABI immediately.
  - No compile-time size/offset assertions are present in this header.
  - Many fields are undocumented here, so misuse requires external register/spec knowledge.
  - `v10_gfx_meta_data` alignment requirements are only comments, so callers must enforce them.
- Study notes:
  - Treat named fields as register mirrors grouped by function: queue control, pointers, tracing, counters, save/restore.
  - The many reserved slots imply this file is generated or mechanically derived from a hardware register map.
  - `gfx_mqd` and `compute_mqd` are separate because graphics and compute queues expose different context state.
