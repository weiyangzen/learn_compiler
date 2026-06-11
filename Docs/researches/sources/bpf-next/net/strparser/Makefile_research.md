# Research: sources/bpf-next/net/strparser/Makefile

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/strparser/Makefile`
- Purpose: build glue for the stream parser.
- Important symbols/configuration: compiles `strparser.o` when `CONFIG_STREAM_PARSER` is enabled.
- Integration/risk/study notes: no composite objects or optional pieces; the feature is all-or-nothing from this directory’s perspective.
