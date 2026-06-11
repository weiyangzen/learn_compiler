# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-anysee.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-anysee.c`
- Purpose: Anysee remote keymap.
- Important symbols: `anysee[]`, `anysee_map`, `RC_PROTO_NEC`, `RC_MAP_ANYSEE`.
- Dependencies/integration: standard `rc_map_register()` module; uses NEC protocol and symbolic `KEY_FN` for F1/F2 buttons.
- Risks/study notes: multiple function-like buttons share generic Linux keycodes (`KEY_FN`, `KEY_VIDEO`, `KEY_SCREEN`), so userspace meaning depends on higher layers.
