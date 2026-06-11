# Research: sources/bpf-next/net/strparser/Kconfig

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/strparser/Kconfig`
- Purpose: declares the `CONFIG_STREAM_PARSER` build option.
- Important symbols/configuration: `config STREAM_PARSER` is a `def_bool n`, so the parser is opt-in and disabled by default unless selected elsewhere.
- Integration/risk/study notes: because there is no prompt/help text here, enablement intent must come from other Kconfig entries that `select` or depend on it.
