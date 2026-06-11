# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-em-terratec.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-em-terratec.c`
- Purpose: Terratec remote keymap.
- Important symbols: `em_terratec[]`, `em_terratec_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_EM_TERRATEC`.
- Dependencies/integration: RC-core map module.
- Risks/study notes: includes `KEY_PRINT` and `KEY_BACKSPACE`, reflecting application-specific bindings rather than pure STB semantics.
