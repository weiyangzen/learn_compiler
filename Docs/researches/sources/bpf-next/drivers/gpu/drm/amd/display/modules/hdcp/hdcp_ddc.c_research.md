# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_ddc.c

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_ddc.c`
- Purpose: low-level HDCP message transport over HDMI I2C DDC and DP AUX/DPCD.
- Important symbols/config: `mod_hdcp_ddc_message_id`, `hdcp_i2c_offsets`, `hdcp_dpcd_addrs`, `HDCP_I2C_ADDR`, `HDCP_MAX_AUX_TRANSACTION_SIZE`, shared `read`/`write` helpers, and per-message wrappers such as `mod_hdcp_read_ake_cert`, `mod_hdcp_write_eks`, `mod_hdcp_write_poll_read_lc_fw`.
- Dependencies: `mod_hdcp->config.ddc.funcs` supplies platform I2C/AUX callbacks, including atomic write-poll-read operations; message buffers are stored in `hdcp->auth.msg`.
- Integration role: this is the transport boundary used by HDCP1/HDCP2 execution code; it also handles DP-vs-HDMI wire-format differences where DP omits the message ID byte and HDMI includes full frames.
- Risks/study notes: register/offset tables are ABI-critical; AUX transfers are chunked to 16 bytes; DP receiver ID list assembly is nontrivial and worth checking carefully if repeater auth breaks.
