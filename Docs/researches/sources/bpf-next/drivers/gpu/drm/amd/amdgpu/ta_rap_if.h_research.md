# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ta_rap_if.h

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ta_rap_if.h`
- Purpose: TA shared-memory protocol definition for RAP validation.
- Important symbols/configuration: `RSP_ID_MASK`, `RSP_ID()`, enums `ta_rap_status`, `ta_rap_cmd`, `ta_rap_validation_method`, and `struct ta_rap_shared_memory`.
- Dependencies: none beyond fixed-width integer types; this is a wire-format header.
- Integration role: defines the exact host/TA ABI for RAP initialize/validate exchanges, including command ID, validation method, status, and output counters.
- Risks: extremely ABI-sensitive. Reserved padding suggests forward compatibility, but changing sizes/order would break TA communication.
- Study notes: note that status values start at `1`, unlike some other TA protocols in this tree.
