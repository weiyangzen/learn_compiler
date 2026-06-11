# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-behold.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-behold.c`
- Purpose: keymap for BeholdTV 60x/M6 series remotes using NECX-style full codes.
- Important symbols: `behold[]`, `behold_map`, `RC_PROTO_NECX`, `RC_MAP_BEHOLD`.
- Dependencies/integration: RC-core map with full extended scancodes, not just low-byte data.
- Risks/study notes: comments flag several questionable assignments (`XXX`), so this table should be read as best-effort, not authoritative hardware truth.
