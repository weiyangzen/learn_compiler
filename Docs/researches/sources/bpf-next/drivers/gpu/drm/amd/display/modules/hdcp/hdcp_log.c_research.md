# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_log.c

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_log.c`
- Purpose: HDCP logging utilities: binary message dump, DDC trace emission, and enum/state stringification.
- Important symbols: `mod_hdcp_dump_binary_message`, `mod_hdcp_log_ddc_trace`, `mod_hdcp_status_to_str`, `mod_hdcp_state_id_to_str`.
- Dependencies: relies on log macros from `hdcp_log.h` and message buffers embedded in `struct mod_hdcp`.
- Integration role: used by trace macros to print protocol payloads and make state/status diagnostics human-readable.
- Risks/study notes: `mod_hdcp_dump_binary_message` writes only if the destination buffer is large enough and otherwise silently leaves it unchanged; state-to-string tables must be kept synchronized with enum growth.
