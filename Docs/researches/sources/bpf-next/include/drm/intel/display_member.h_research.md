# Research: sources/bpf-next/include/drm/intel/display_member.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/display_member.h`
Small compile-time layout guard for the split Intel display stack: `__intel_generic_device` models the relative placement of `struct drm_device` and `struct intel_display *`, and `INTEL_DISPLAY_MEMBER_STATIC_ASSERT()` checks that parent driver structs keep the same offset delta. It depends on `offsetof`, `static_assert`, `__stringify`, and `drm_device.h`, and its integration role is enabling display code to recover `intel_display` from different parent device types without including their full definitions; the risk is intentional ABI-by-layout coupling, so any parent struct drift becomes a build break.
