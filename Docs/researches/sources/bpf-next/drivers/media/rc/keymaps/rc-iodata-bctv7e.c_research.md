# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-iodata-bctv7e.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-iodata-bctv7e.c`
- Purpose: IO-DATA BCTV7E keymap.
- Important symbols: `iodata_bctv7e[]`, `iodata_bctv7e_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_IODATA_BCTV7E`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: unusual symbolic keys like `KEY_L`, `KEY_M`, `KEY_VCR` reflect tuner-app semantics rather than generic desktop/media conventions.
