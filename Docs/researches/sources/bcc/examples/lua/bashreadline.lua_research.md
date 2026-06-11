# Research: sources/bcc/examples/lua/bashreadline.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/bashreadline.lua`
- Purpose: Lua front-end for the bash-readline perf-buffer example.
- Key symbols/config: loads `bashreadline.c`, attaches a return uprobe on `/bin/bash:readline`, decodes perf events with an explicit struct signature, and prints `TIME PID COMMAND`.
- Integration/risk/study notes: depends on `bcc-lua`, LuaJIT `ffi`, and the neighboring C source; integration is clean because the C and Lua sides share the same struct layout manually.
