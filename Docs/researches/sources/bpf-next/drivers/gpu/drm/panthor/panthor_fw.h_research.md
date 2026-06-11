# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_fw.h

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_fw.h`
- Purpose: definition of the host<->firmware shared-memory ABI and FW helper API.
- Important symbols/config: interface structs for global, CSG, and CS control/input/output blocks; request/event bit masks (`GLB_*`, `CSG_*`, `CS_*`), state encodings, perfcnt-related FW fields, and helper macros `panthor_fw_toggle_reqs`, `panthor_fw_update_reqs`, `panthor_fw_update_reqs64`; exported accessors/wait helpers and inline suspend/resume aliases.
- Dependencies/integration: consumed by FW management, scheduler, heap, and queue setup code to interpret shared memory exactly.
- Risks/study notes: comments call out a key implementation constraint: req fields are updated under spinlock because interface memory is not safely amenable to atomic cmpxchg on current mappings; this header is effectively the internal firmware ABI contract.
