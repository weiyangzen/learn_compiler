# Research: sources/bpf-next/drivers/gpu/drm/amd/include/v9_structs.h

Source group: `group-001578-0f04e513b03f`
Grouped report: `Docs/researches/groups/group-001578-0f04e513b03f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/v9_structs.h`

Defines earlier-generation AMD GPU queue/state layouts: `v9_sdma_mqd`, `v9_mqd`, `v9_mqd_allocation`, `v9_ce_ib_state`, `v9_de_ib_state`, and `v9_gfx_meta_data`. Like the v12 header, this is a hardware-layout header built from `uint32_t` DWORDs, but it also includes a few software convenience wrappers and overlay unions.

Key symbols are `v9_mqd` for compute queue state and `v9_sdma_mqd` for SDMA queues. `v9_mqd` includes compute program/setup registers, queue and IB pointers (`cp_hqd_*`), context-save addresses, GDS state, doorbell IDs, and telemetry timestamps. The two unions are important compatibility mechanisms: one overlays `compute_static_thread_mgmt_se4..7` with newer XCC/chunk fields, and another overlays reserved slots with `pm4_target_xcc_in_xcp` and `cp_mqd_stride_size`. `v9_mqd_allocation` extends the raw MQD with driver-managed side memory (`wptr_poll_mem`, `rptr_report_mem`, dynamic CU/RB masks), showing that the raw ABI struct is often embedded in a larger software allocation. `v9_ce_ib_state`, `v9_de_ib_state`, and `v9_gfx_meta_data` model graphics preemption/context-save metadata, including chained IB state and alignment-sensitive payload placement.

Integration-wise, this header bridges queue-management code and GPU microcode for v9 hardware. The MQD structs represent what must be written to or restored from GPU-visible memory, while the metadata structs package command processor state used during graphics preemption/context save. The comments about CSA format and alignment make that role explicit.

Risks are again layout sensitivity and multi-generation overloading. The unions mean the same DWORDs have different meanings on different hardware paths, so consumers must pick the correct interpretation externally. `v9_mqd_allocation` mixes ABI data with driver-only fields, so callers must distinguish raw MQD size from enclosing allocation size. The graphics metadata structs also depend on exact alignment and total-byte assumptions called out in comments; breaking those would invalidate firmware expectations. Study notes: this file is structurally denser than v12 because it exposes overlay evolution and software wrappers, so it is useful for understanding how AMDGPU keeps one physical MQD layout compatible across closely related GPU variants.
