# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_test.h

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_test.h`
- Purpose: declarations for DP compliance-test hooks and debugfs registration.
- Important symbols/config:
  - Exposes reset, request parsing, config override, PHY test, short-pulse handling, and debugfs registration APIs.
- Dependencies:
  - Forward declarations only.
- Integration role:
  - Lets generic DP hotplug/modeset code call into compliance-test support when needed.
- Risks:
  - None visible in the header.
- Study notes:
  - The function list reflects the full lifecycle: request capture, config override, execution, cleanup/inspection.
