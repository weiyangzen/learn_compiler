# Research: sources/bcc/examples/lua/usdt_ruby.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/usdt_ruby.lua`
- Purpose: demonstrates USDT tracing from Ruby’s `method__entry` probe.
- Key symbols/config: BPF program uses `bpf_usdt_readarg(2, ...)` to fetch function-name pointer; Lua front-end enables the probe for a given PID and traces via pipe.
- Integration/risk/study notes: requires a Ruby runtime exposing the expected USDT probe shape; usage string says `rubysyms.lua`, which looks stale relative to filename.
