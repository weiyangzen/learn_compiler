# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-dib0700-rc5.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dib0700-rc5.c`
- Purpose: large RC5 keymap merged from multiple dib0700-device remotes.
- Important symbols: `dib0700_rc5_table[]`, `dib0700_rc5_map`, `RC_PROTO_RC5`, `RC_MAP_DIB0700_RC5_TABLE`.
- Dependencies/integration: one module covers Pinnacle, Terratec, Hauppauge, Leadtek, and Nova-TD remotes.
- Risks/study notes: same “real mess” comment as the NEC companion file; this is a study case in historical accumulation rather than clean per-device separation.
