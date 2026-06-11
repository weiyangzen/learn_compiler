# Research: sources/bpf-next/include/drm/display/drm_hdcp_helper.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_hdcp_helper.h`
- Purpose: small helper interface around HDCP policy exposed to DRM connectors.
- Important symbols: revoked-KSV checking, attachment of the content-protection property, and content-protection state updates.
- Dependencies/integration: sits above `drm_hdcp.h`, integrating with `drm_device` and `drm_connector`.
- Risks: this file is policy surface only; real correctness depends on implementations feeding it validated HDCP state and KSV lists.
- Study notes: likely consumed by connector drivers that implement HDCP state machines elsewhere and need common property handling.
