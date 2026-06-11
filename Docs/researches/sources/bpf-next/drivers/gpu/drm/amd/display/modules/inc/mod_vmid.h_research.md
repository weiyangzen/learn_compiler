# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_vmid.h

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_vmid.h`
- Purpose: interface for VMID allocation/reset logic in the display stack.
- Important symbols: `MAX_VMID`, opaque `mod_vmid`, `mod_vmid_get_for_ptb`, `mod_vmid_reset`, `mod_vmid_create`, `mod_vmid_destroy`.
- Dependencies: includes `dc.h` and references `dc_virtual_addr_space_config`.
- Integration role: lets display code map page-table bases to VMIDs without exposing implementation.
- Risks/study notes: header-only in this subset; `MAX_VMID 16` is a hard architectural limit exposed at API level.
