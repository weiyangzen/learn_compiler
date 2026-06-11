# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/vm_helper.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/vm_helper.h`
- Purpose: helper state for tracking VMID usage across HUBP instances.
- Important symbols: `MAX_HUBP`, `vmid_usage`, `vm_helper`, and init/mark-used helpers.
- Dependencies/integration: depends on `dc_types.h`; likely supports resource or VM programming flows that need lightweight VMID allocation bookkeeping.
- Risks/study notes: `vmid_usage[2]` is unexplained in this header, so semantics must be confirmed in implementation; fixed HUBP count mirrors other hardware maxima and should be kept generation-aware.
