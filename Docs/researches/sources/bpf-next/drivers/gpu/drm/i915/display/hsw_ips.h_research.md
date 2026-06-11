# Research: sources/bpf-next/drivers/gpu/drm/i915/display/hsw_ips.h

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/hsw_ips.h`
- Purpose: exported interface for IPS support on Haswell/Broadwell-era display pipelines.
- Important symbols: disable/update/config/debugfs entry points and `hsw_crtc_supports_ips()`.
- Dependencies: forward declarations only; same `#ifdef I915` stub pattern as nearby headers.
- Integration role: lets the atomic/display code call IPS helpers without pulling in implementation details.
- Risks: no local validation; stubs return neutral values when `I915` is not built.
- Study notes: use this header to locate all IPS touchpoints in the rest of the display pipeline.
