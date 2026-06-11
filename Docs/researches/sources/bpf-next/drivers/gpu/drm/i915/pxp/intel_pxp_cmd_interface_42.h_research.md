# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd_interface_42.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd_interface_42.h`
- Purpose: defines firmware packet formats and command IDs for PXP API version 4.2 interactions used by the legacy TEE path.
- Important symbols: `PXP42_CMDID_INIT_SESSION`, `PXP42_CMDID_INVALIDATE_STREAM_KEY`, `pxp42_create_arb_in/out`, `pxp42_inv_stream_key_in/out`.
- Dependencies/integration: includes common header format from `intel_pxp_cmd_interface_cmn.h`; used by `intel_pxp_tee.c`.
- Risks/study notes: structs are `__packed`, so layout is protocol-sensitive. `protection_mode` and `session_id` are explicit wire fields, not host-only metadata.
