# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-cinergy.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-cinergy.c`
- Purpose: generic Cinergy remote keymap.
- Important symbols: `cinergy[]`, `cinergy_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_CINERGY`.
- Dependencies/integration: RC-core map registration.
- Risks/study notes: includes mouse-like buttons `BTN_LEFT`/`BTN_RIGHT`, so this map is not purely keyboard/media oriented and may affect consumers assuming only `KEY_*` events.
