# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_context.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_context.h`
Defines `struct pvr_context`, context priorities, lookup/reference helpers, and device/file context APIs. Important fields are `vm_ctx`, FW object/data, `faulty` state, per-type queue union, and `file_link`; inline helpers map job type to queue and safely look up contexts from file handles or FW IDs with refcount protection. Integration role is the main context object model used across job submission, reset handling, and teardown. Risk/study note: `pvr_context_lookup_id()` assumes xarray entries may remain visible briefly after refcount hits zero, hence the explicit `kref_get_unless_zero()` guard.
