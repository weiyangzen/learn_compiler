# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hdcp/hdcp_msg.c

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hdcp/hdcp_msg.c`
- Purpose: transports HDCP 1.4/2.2 protocol messages over HDMI I2C or DP AUX/DPCD, keyed by signal type and HDCP message ID.
- Important symbols: `hdcp_cmd_is_read`, `hdcp_i2c_offsets`, and `hdcp_dpcd_addrs` are the core protocol tables; `hdmi_14_process_transaction` builds `i2c_command` payloads; `dpcd_access_helper` chunks AUX transfers and special-cases KSV FIFO reads; `dc_process_hdcp_msg` does validation, dispatch, and retries.
- Dependencies: uses `dm_helpers_submit_i2c`, `core_link_read_dpcd`, `core_link_write_dpcd`, `dc_link` capabilities, signal enums, and HDCP message/type definitions.
- Integration role: central message-processing entry point for HDCP authentication flows across HDMI and DP links.
- Risks/study notes: HDCP 2.2 currently reuses 1.4 transport handlers with `//todo version2.2`; invalid DPCD offsets like `0xFFFFFFFF` are table values and depend on callers never requesting unsupported messages; KSV FIFO path mutates both `data` and `length` in-loop and is worth reading carefully during debugging.
