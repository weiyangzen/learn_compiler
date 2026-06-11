# Research: sources/bpf-next/drivers/platform/chrome/cros_typec_vdm.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_typec_vdm.c`
- Purpose: helper logic for forwarding USB PD Vendor Defined Messages between the ChromeOS EC and Linux Type-C altmode layer.
- Important symbols: `cros_typec_handle_vdm_attention()` and `..._response()` fetch `EC_CMD_TYPEC_VDM_RESPONSE`, match altmodes by SVID/opos, and invoke `typec_altmode_attention()` or `typec_altmode_vdm()`; `port_amode_ops` provides `.enter` and `.vdm` methods that send VDM requests back through `TYPEC_CONTROL_COMMAND_SEND_VDM_REQ`.
- Dependencies/config: EC Type-C state (`struct cros_typec_data`, `typec_match_altmode()`), PD VDO macros, Linux altmode ops.
- Integration role: sits between EC event handling and altmode drivers for partner/port VDM traffic.
- Risks: attention handler loops until `vdm_attention_left` clears, but exits permanently on first unmatched altmode; `.enter` hardcodes `SVDM_VER_2_0`; payload copy starts at `vdo[i-1]`, so caller count semantics matter.
- Study notes: distinguish “port altmode ops used to send VDMs” from the separate altmode registration helpers in `cros_typec_altmode.c`.
