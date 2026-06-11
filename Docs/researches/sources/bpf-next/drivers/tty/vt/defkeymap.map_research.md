# Research: sources/bpf-next/drivers/tty/vt/defkeymap.map

Source group: `group-003392-35a0c1a9993b`
Grouped report: `Docs/researches/groups/group-003392-35a0c1a9993b_research.md`

## `sources/bpf-next/drivers/tty/vt/defkeymap.map`
- Source data for the default VT keymap; optionally transformed into generated `defkeymap.c` by `loadkeys --mktable --unicode`.
- Important content: keymap set declarations, modifier-specific `keycode` mappings, console switching/debug actions, escape-sequence `string` definitions, and many `compose` rules for extended characters.
- Risks/study notes: this is configuration, but it directly affects runtime keyboard behavior. Comments show deliberate tradeoffs around `AltGr` and `Boot` mappings, and the visible replacement characters in compose rules make file encoding/rendering a real maintenance concern.
