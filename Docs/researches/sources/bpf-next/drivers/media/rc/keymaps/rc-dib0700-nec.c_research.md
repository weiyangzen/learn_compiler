# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-dib0700-nec.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dib0700-nec.c`
- Purpose: large NEC keymap merged from multiple dib0700-based devices.
- Important symbols: `dib0700_nec_table[]`, `dib0700_nec_map`, `RC_PROTO_NEC`, `RC_MAP_DIB0700_NEC_TABLE`.
- Dependencies/integration: single RC-core keymap serving Pixelview, EvolutePC, and Elgato variants.
- Risks/study notes: comments explicitly call the table “a real mess”; mixed-device aggregation is the core maintenance risk and makes provenance/debugging harder.
