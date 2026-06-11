# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia.c`
- Purpose: generic Avermedia remote keymap.
- Important symbols: `avermedia[]`, `avermedia_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_AVERMEDIA`.
- Dependencies/integration: standard map registration.
- Risks/study notes: several keys are mapped to application-oriented functions like `KEY_PRINT`, `KEY_CAMERA`, `KEY_SEARCH`; behavior depends strongly on userspace interpretation.
