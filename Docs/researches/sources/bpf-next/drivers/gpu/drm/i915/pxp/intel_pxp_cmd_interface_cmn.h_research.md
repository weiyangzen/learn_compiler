# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd_interface_cmn.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd_interface_cmn.h`
- Purpose: shared PXP firmware protocol definitions.
- Important symbols: `PXP_APIVER(x, y)`, `enum pxp_status`, and `struct pxp_cmd_header`.
- Dependencies/integration: included by both 4.2 and 4.3 packet definition headers; status codes are the subset handled in kernel logic.
- Risks/study notes: `header` uses a union for input `stream_id` vs output `status`; misuse across request/response directions would be easy. Bitfield macros define session-valid/app-type/session-id encoding.
