# Research: sources/bpf-next/scripts/recordmcount.pl

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/recordmcount.pl`
Older Perl implementation of recordmcount: discovers mcount callsites via `nm`/`objdump`, emits temporary assembly for `__mcount_loc`, and links it back, with extra symbol-globalization steps for static functions. It depends on many external binutils tools and architecture-specific regex configuration near the top; compared with the C version it is more shell/tool driven and more exposed to output-format drift.
