# Research: sources/bcc/examples/lua/strlen_count.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/strlen_count.lua`
- Purpose: traces `strlen()` arguments for a given PID using a C uprobe embedded via Lua.
- Key symbols/config: `PID` placeholder is string-substituted into C source; probe reads `PT_REGS_PARM1(ctx)` into a 128-byte stack buffer and prints via trace pipe.
- Integration/risk/study notes: PID filtering happens in BPF; fixed buffer truncates long strings and assumes readable user memory.
