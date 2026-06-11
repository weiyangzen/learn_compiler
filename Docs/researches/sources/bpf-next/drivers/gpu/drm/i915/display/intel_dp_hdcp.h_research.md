# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_hdcp.h

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_hdcp.h`
- Purpose: declaration header for DP HDCP initialization.
- Important symbols/config:
  - `int intel_dp_hdcp_init(struct intel_digital_port *dig_port, struct intel_connector *intel_connector);`
- Dependencies:
  - Forward declarations only.
- Integration role:
  - Lets connector/DP setup code hook HDCP shims onto a connector.
- Risks:
  - Header guard name is unusual: `__INTEL_DP_HDCP___` with three trailing underscores; not broken by itself, but it stands out as typo-prone and inconsistent.
- Study notes:
  - No transport detail here; the `.c` file contains all interesting behavior.
