# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-a16d.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-a16d.c`
- Purpose: Avermedia A16D keymap.
- Important symbols: `avermedia_a16d[]`, `avermedia_a16d_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_AVERMEDIA_A16D`.
- Dependencies/integration: standard RC-core map module.
- Risks/study notes: contains duplicated media-style semantics (`KEY_REWIND` appears twice in intent terms, one entry near digits and one transport section), so read labels, not assumptions, when debugging.
