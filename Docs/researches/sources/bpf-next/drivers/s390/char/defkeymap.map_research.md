# Research: sources/bpf-next/drivers/s390/char/defkeymap.map

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/char/defkeymap.map`
- Purpose: human-readable source map used to generate `defkeymap.c`.
- Important symbols/config: declares active keymaps `0-1,4-5`, EBCDIC codepage-037 key bindings, control/shift-control AID mappings, function-string escape sequences, and compose rules for `^c/^d/^z`.
- Dependencies/integration: fed through `loadkeys --mktable`; semantically aligned with the 3270 keyboard driver and `ctrlchar`.
- Risks/study notes: authoritative source for the generated C file; comments already note missing F21-F24 strings.
