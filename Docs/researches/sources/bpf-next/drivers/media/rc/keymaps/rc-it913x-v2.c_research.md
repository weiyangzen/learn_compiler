# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-it913x-v2.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-it913x-v2.c`
- Purpose: combined NECX keymap for “ITE Generic remotes Version 2”, again covering multiple remote types.
- Important symbols: `it913x_v2_rc[]`, `it913x_v2_map`, `RC_PROTO_NECX`, `RC_MAP_IT913X_V2`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: one scancode `0x866b18` is assigned both `KEY_VOLUMEDOWN` and `KEY_CHANNELDOWN`, a visible conflict; several comments also admit unassigned or approximate button semantics.
