# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-dm1105-nec.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dm1105-nec.c`
- Purpose: remote keymap for DVBWorld/DM1105 devices.
- Important symbols: `dm1105_nec[]`, `dm1105_nec_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_DM1105_NEC`.
- Dependencies/integration: RC-core map module.
- Risks/study notes: despite the filename, `rc_proto` is `RC_PROTO_UNKNOWN`; also `KEY_RECORD` is used for both “rec” and “cap”, so distinct physical meanings collapse.
