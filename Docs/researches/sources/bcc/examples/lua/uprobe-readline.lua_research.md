# Research: sources/bcc/examples/lua/uprobe-readline.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/uprobe-readline.lua`
- Purpose: simpler readline tracer that prints to trace pipe directly.
- Key symbols/config: uprobe copies `ptregs.ax` into a 40-byte buffer and `print()`s from BPF DSL; user space reads `bpf.tracelog()`.
- Integration/risk/study notes: short fixed buffer and architecture-specific register usage make it a teaching example only.
