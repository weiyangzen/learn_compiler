# Research: sources/bpf-next/drivers/gpu/drm/amd/include/v12_structs.h

Source group: `group-001578-0f04e513b03f`
Grouped report: `Docs/researches/groups/group-001578-0f04e513b03f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/v12_structs.h`

Defines fixed-layout MQD/HQD memory images for AMD GPU v12-era engines: `v12_gfx_mqd`, `v12_sdma_mqd`, `v12_compute_mqd`, `v12_1_compute_mqd`, and `v12_1_mes_mqd`. The file is ABI-facing: every member is a `uint32_t`, and most fields carry explicit DWORD offset comments, indicating these structs are meant to mirror hardware/firmware register snapshots or queue descriptors exactly.

Important symbols are the queue-control and address fields rather than the long reserved spans: graphics queue state (`cp_gfx_hqd_*`, `cp_mqd_*`, `fence_address_*`), SDMA ring/IB/doorbell state (`sdmax_rlcx_*` plus driver-only `sdma_engine_id`/`sdma_queue_id`), and compute/MES queue state (`compute_*`, `cp_hqd_*`, `ctx_save_*`, `control_buf_*`, `draw_ring_*`, `dfwx_*`). `v12_1_compute_mqd` and `v12_1_mes_mqd` expand the layout substantially versus `v12_compute_mqd`, adding more user-data slots, XCC-related fields (`pm4_target_xcc_in_xcp`, `xcc_sync_counter`, `compute_current_logical_xcc_id`), queue-connect addresses, and larger telemetry/state regions. Dependencies visible from the source are minimal but strict: the file requires a prior definition of `uint32_t`, and all users must preserve native 32-bit field ordering and total struct size.

Integration role is as a shared contract between the DRM/AMDGPU driver and GPU scheduling/queue-management firmware or hardware blocks. These headers let setup/restore code populate the right DWORDs for graphics, SDMA, compute, and MES-managed queues without per-field translation. The many `reserved_*` slots are part of that contract too: they preserve exact offsets for later generations and internal firmware state.

Main risks are ABI drift and misleading metadata. The file is manually bulky, so any field insertion/removal would silently corrupt hardware layout. Some offset comments in `v12_sdma_mqd` are clearly inconsistent (`reserved_71` onward resets comment offsets to `0`, `1`, etc.), so declaration order is more trustworthy than comments. The header guard is `V12_STRUCTS_H_`, but the closing comment says `V11_STRUCTS_H_`, which is harmless to compilation but a maintenance smell. Study this file as generated/ABI data, not as algorithmic code: focus on engine-specific clusters, compare v12 vs v12.1 variants, and treat reserved ranges as occupied address space.
