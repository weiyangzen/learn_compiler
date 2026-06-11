# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-apac-viewcomp.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-apac-viewcomp.c`
- Purpose: keymap for the apac_viewcomp remote.
- Important symbols: `apac_viewcomp[]`, `apac_viewcomp_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_APAC_VIEWCOMP`.
- Dependencies/integration: classic map-only module registered with RC-core.
- Risks/study notes: comments expose label ambiguities (`vol up`/`vol down`, `chn up`/`chn down`) but the code is internally consistent; protocol remains legacy/unspecified.
