# Research: sources/bpf-next/tools/perf/ui/browsers/map.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/browsers/map.c`
Purpose: simple TUI browser for symbols in a single `struct map`/DSO.

Important symbols/configuration: `struct map_browser`, `map_browser__write`, `map_browser__search`, `map_browser__run`, `map__browse`. Search supports address (`0x...`) or symbol name, but only when `verbose > 0`.

Dependencies/integration: consumes `map`, `dso`, and symbol RB-tree contents and renders them through generic `ui_browser` helpers.

Risks: `symbol__browser_index()` is explicitly “uber-kludgy”, depending on layout assumptions around `struct symbol` storage; search index caching only exists in verbose mode; width calculation is address-width based, so very long names still truncate.

Study notes: useful as a minimal example of a browser backed by an RB tree, much simpler than `hists.c`.
