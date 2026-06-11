# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd.c`
- Purpose: emits GPU command streams used to terminate a PXP session through a kernel-owned VCS context.
- Important symbols: `pxp_emit_session_selection()`, `pxp_emit_inline_termination()`, `pxp_request_commit()`, and `intel_pxp_terminate_session()`.
- Dependencies/integration: depends on request/ring helpers, GPU command opcodes (`MFX_WAIT`, `MI_FLUSH_DW`, `MI_SET_APPID`, `CRYPTO_KEY_EXCHANGE`), and the VCS context created in `intel_pxp.c`.
- Risks/study notes: session termination waits only `HZ/5`; timeout returns `-ETIME`. Breadcrumb init is optional per engine. Command buffer sizing is manual via `SESSION_TERMINATION_LEN(1) + WAIT_LEN`.
