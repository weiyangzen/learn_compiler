# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd_interface_43.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd_interface_43.h`
- Purpose: defines firmware packet formats/limits for PXP API version 4.3, mainly GSC-backed flows including HuC auth and arb session creation.
- Important symbols: `PXP43_CMDID_START_HUC_AUTH`, `PXP43_CMDID_NEW_HUC_AUTH`, `PXP43_CMDID_INIT_SESSION`, `PXP43_MAX_HECI_INOUT_SIZE`, `pxp43_*` structs, and stream-id bit definitions.
- Dependencies/integration: used by `intel_pxp_gsccs.c` and `intel_pxp_huc.c`.
- Risks/study notes: packet size constants are critical to shared buffer sizing in GSCCS backend. Session creation uses encoded `header.stream_id` bits rather than separate session fields as in 4.2.
