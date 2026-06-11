# Research: sources/bpf-next/scripts/profile2linkerlist.pl

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/profile2linkerlist.pl`
Transforms sorted `readprofile` output into linker-script entries like `*(.text.func)` for hot functions. It has no state beyond a regex on each input line; risk is that its parsing assumes a narrow `readprofile` output shape.
