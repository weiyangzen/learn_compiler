# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-m135a.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-m135a.c`
- Purpose: combined keymap for Avermedia M135A boards shipping with two different remote models, RM-JX and RM-K6.
- Important symbols: `avermedia_m135a[]`, `avermedia_m135a_map`, `RC_PROTO_NEC`, `RC_MAP_AVERMEDIA_M135A`; comments split entries by remote type.
- Dependencies/integration: one RC-core map intentionally aggregates multiple NEC scancode sets for a single device family.
- Risks/study notes: mixed-variant tables can hide accidental overlaps and make provenance harder to trace; useful study point for how kernel keymaps sometimes unify hardware bundles rather than one-remote-per-file.
