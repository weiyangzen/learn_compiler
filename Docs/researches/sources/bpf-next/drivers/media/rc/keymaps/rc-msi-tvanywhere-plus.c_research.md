# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-msi-tvanywhere-plus.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-msi-tvanywhere-plus.c`
- Purpose: keymap for MSI TV@nywhere Plus remotes, with detailed layout notes.
- Important symbols: `msi_tvanywhere_plus[]`, `msi_tvanywhere_plus_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_MSI_TVANYWHERE_PLUS`.
- Dependencies/integration: standard RC-core registration.
- Risks/study notes: comments describe duplicate button codes that differ only by an added `0x20` and may be indistinguishable in practice; this is the main behavioral caveat.
