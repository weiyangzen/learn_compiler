# Research: sources/bpf-next/drivers/gpu/drm/amd/include/vi_structs.h

Source group: `group-001580-b34f504aa73c`
Grouped report: `Docs/researches/groups/group-001580-b34f504aa73c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/vi_structs.h`
- Purpose: fixed-layout data structures for VI-era MQDs and graphics/IB preemption metadata. This is ABI-like driver-to-hardware/firmware layout code, not general-purpose C structs.
- Important symbols/configuration:
  - `struct vi_sdma_mqd`: SDMA queue descriptor with many reserved DWORDs and two driver-internal fields at slots 126/127: `sdma_engine_id`, `sdma_queue_id`.
  - `struct vi_mqd`: large compute MQD containing dispatch state, user-data registers, HQD state, save/restore timing fields, and trailing `reserved_t[256]`.
  - `struct vi_mqd_allocation`: wraps `vi_mqd` plus extra software-tracked memory fields.
  - `vi_ce_ib_state`, `vi_de_ib_state`, and chained-IB variants model CE/DE preemption payloads.
  - `vi_gfx_meta_data` and `vi_gfx_meta_data_chained_ib` are explicitly sized to 4 KB.
- Dependencies:
  - Relies on `uint32_t`; the defining include is not present here, so upstream include order matters.
  - Consumers must preserve exact field order and width; no packing directives are present.
- Integration role: shared layout contract between kernel queue management, command submission/preemption logic, and hardware microcode expectations.
- Risks:
  - Layout is fragile: changing field order, width, or compiler packing assumptions would break hardware-facing ABI.
  - The header contains many reserved fields; reusing them without version gating would be dangerous.
  - There is an odd identifier `cp_mqd_connect_endvi_sdma_mqd_pq_wptr`, which looks like a concatenation/typo but is part of the visible ABI surface.
- Study notes:
  - Comments encode alignment requirements for embedded payloads, which matter as much as field content.
  - The chained and non-chained metadata structs are separate 4 KB formats, not a single optional superset.
