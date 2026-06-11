# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_quirks.h

Source group: `group-001666-11c7e6d62aa6`
Grouped report: `Docs/researches/groups/group-001666-11c7e6d62aa6_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_quirks.h`
- Purpose: defines the quirk ID enum and the query/init API.
- Important symbols/config: `enum intel_quirk_id` includes both platform-level and DPCD/sink-level quirks, notably `QUIRK_FW_SYNC_LEN` and `QUIRK_DISABLE_EDP_PANEL_REPLAY`.
- Dependencies and integration: included wherever code needs to initialize quirk state or gate behavior on a known quirk bit.
- Risks and study notes: this is a shared contract file; adding enum members changes bit positions used in masks, so it must stay synchronized with all producers and consumers.
