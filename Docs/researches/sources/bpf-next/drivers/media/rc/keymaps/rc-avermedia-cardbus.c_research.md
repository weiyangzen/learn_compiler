# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-cardbus.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-cardbus.c`
- Purpose: keymap for Avermedia CardBus remotes.
- Important symbols: `avermedia_cardbus[]`, `avermedia_cardbus_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_AVERMEDIA_CARDBUS`.
- Dependencies/integration: RC-core registration only.
- Risks/study notes: dense table with many UI/media functions; it uses uncommon codes like `KEY_ANGLE`, `KEY_SAVE`, `KEY_DOT`, which may matter for application bindings.
