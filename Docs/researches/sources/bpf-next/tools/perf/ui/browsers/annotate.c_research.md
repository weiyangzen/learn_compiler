# Research: sources/bpf-next/tools/perf/ui/browsers/annotate.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/ui/browsers/annotate.c`
Main disassembly/source annotation TUI: it renders annotation lines, tracks hottest instructions in an rb-tree, supports jump/call following, forward/backward string search, source toggling, percentage mode cycling, branch counter help, type-display via DWARF debuginfo, and perf-top refresh semantics. It integrates deeply with `util/annotate*`, `evsel/hists`, `map_symbol`, and global `annotate_opts`; study risks are the heavy mutable global state, complex lifetime handling when reannotating or switching source modes, and the amount of UI logic tied directly to annotation internals.
