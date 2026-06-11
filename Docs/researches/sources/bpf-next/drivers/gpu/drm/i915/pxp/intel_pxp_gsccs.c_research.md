# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_gsccs.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_gsccs.c`
- Purpose: GSC-CS backend for PXP messaging, session creation/teardown, HuC/GSC readiness checks, and execution-resource management on platforms with a GSC engine.
- Important symbols: `gsccs_send_message*()`, `intel_pxp_gsccs_create_session()`, `intel_pxp_gsccs_end_arb_fw_session()`, `intel_pxp_gsccs_is_ready_for_sessions()`, and init/fini resource paths.
- Dependencies/integration: uses GSC HECI non-privileged submission, internal GEM objects/VMAs for packet and batch buffers, `tee_mutex` for serialized messaging, and runtime PM around HW init/fini.
- Risks: reply validity marker, pending-bit retry flow, and message handle reuse are protocol-critical. Resource init rewires `ce->vm` to the controller GT VM. Platform-config firmware errors set sticky `platform_cfg_is_bad`.
- Study notes: `host_session_handle` is a firmware correlation token, cleaned up with an empty-message call on teardown. Packet buffer is split into input and output halves at `PXP43_MAX_HECI_INOUT_SIZE`.
