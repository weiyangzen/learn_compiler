# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-gadmei-rm008z.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-gadmei-rm008z.c`
- Purpose: keymap for GADMEI RM008Z remotes.
- Important symbols: `gadmei_rm008z[]`, `gadmei_rm008z_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_GADMEI_RM008Z`.
- Dependencies/integration: RC-core registration.
- Risks/study notes: uses `KEY_TAB` as a “back” key and `KEY_ZOOM` for fullscreen, showing typical reuse of generic keycodes where no exact Linux semantic exists.
