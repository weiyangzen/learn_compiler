# Research: sources/bpf-next/drivers/gpu/drm/display/drm_hdcp_helper.c

Source group: `group-001625-9c4565ad80ce`
Grouped report: `Docs/researches/groups/group-001625-9c4565ad80ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_hdcp_helper.c`
- Purpose: two separate helper areas live here: SRM-based HDCP revoked-KSV checking, and DRM connector property plumbing for content protection / HDCP content type.
- Important symbols: `drm_hdcp_check_ksvs_revoked()`, `drm_connector_attach_content_protection_property()`, `drm_hdcp_update_content_protection()`. Internal parsing splits between `drm_hdcp_parse_hdcp1_srm()` and `drm_hdcp_parse_hdcp2_srm()`.
- Dependencies/integration: reads a userspace-provided firmware blob named `display_hdcp_srm.bin` through `request_firmware_direct()`, parses HDCP 1.4 / 2.x SRM layout, then compares 5-byte KSVs against a caller-supplied list. Property helpers integrate with `drm_property`, connector state, sysfs property uevents, and `connection_mutex`.
- Configuration/data: enum property tables `drm_cp_enum_list` and `drm_hdcp_content_type_enum_list` create shared mode_config properties when missing, then attach them per connector. Connector state fields updated are `content_protection` and `hdcp_content_type`.
- Risks: SRM parsing validates lengths and IDs but does not verify DCP signatures here; this file is a parser/filter, not a cryptographic verifier. `drm_hdcp_request_srm()` treats missing firmware as non-fatal and returns zero revoked KSVs. `drm_hdcp_update_content_protection()` requires the connection mutex to be held and intentionally only emits uevents for kernel-driven transitions.
- Study notes: HDCP 1.4 SRM parsing walks multiple VRLs and flattens all KSV entries into one heap buffer; HDCP 2.x parsing extracts the global KSV count from the packed header and copies one contiguous list. Revocation matching is an O(revoked * input) bytewise compare loop.
