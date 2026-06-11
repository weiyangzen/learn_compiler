# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_huc.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_huc.c`
- Purpose: sends the PXP 4.3 HuC load/authenticate command through the TEE/GSC messaging path.
- Important symbols: `intel_pxp_huc_load_and_auth()`, `pxp43_start_huc_auth_in`, and acceptance of `PXP_STATUS_OP_NOT_PERMITTED` as a benign “already loaded” case.
- Dependencies/integration: depends on HuC firmware object DMA address, `intel_pxp_tee_stream_message()`, and PXP component presence.
- Risks/study notes: requires `pxp->pxp_component`; unlike GSCCS PXP session path, this uses the streaming-command interface. Output status validation is stricter than transport success.
