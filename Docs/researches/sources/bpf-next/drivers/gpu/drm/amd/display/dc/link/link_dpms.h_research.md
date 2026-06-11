# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_dpms.h

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_dpms.h`
- Purpose: public DPMS/link-programming API plus selected DSC and payload helpers.
- Important symbols: `link_set_dpms_on`, `link_set_dpms_off`, blanking helpers, MST payload resize APIs, DSC APIs, and `link_calculate_sst_avg_time_slots_per_mtp`.
- Dependencies: includes `link_service.h`.
- Integration role: used by link-service construction and by other link code that needs DPMS-side helper routines.
- Risks: exposes fairly low-level operations, especially DSC toggles and payload resizing, which require consistent pipe/link state.
- Study notes: the header reflects how much runtime link programming remains owned by the link subsystem rather than a narrower HW block layer.
