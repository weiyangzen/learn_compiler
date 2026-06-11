# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_log.h

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_log.h`
- Purpose: macro layer for HDCP logging and trace formatting.
- Important symbols/config: `HDCP_LOG_ERR/VER/FSM/TOP/DDC`, `HDCP_ERROR_TRACE`, `HDCP_NEXT_STATE_TRACE`, `HDCP_DDC_READ_TRACE`, `HDCP_DDC_WRITE_TRACE`, `HDCP_AUTH_COMPLETE_TRACE`; most route to `DRM_DEBUG_KMS` or `pr_debug`.
- Integration role: centralizes logging format across HDCP FSM, topology, DDC, and auth-complete paths.
- Dependencies: expects `mod_hdcp_status_to_str`, `mod_hdcp_state_id_to_str`, `mod_hdcp_dump_binary_message`, and a valid `hdcp->buf`.
- Risks/study notes: DDC trace macros reuse `hdcp->buf` as a scratch formatter buffer, so logging is stateful; `HDCP_LOG_TRA` is a no-op, suggesting trace infrastructure is partly stubbed.
