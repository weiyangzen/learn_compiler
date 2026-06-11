# Research: sources/bcc/tools/biosnoop.lua

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tools/biosnoop.lua`
- Purpose: Lua implementation of a block I/O snooping tool, tracing request start/completion and printing per-I/O latency records.
- Important symbols/configuration: BPF maps `start` and `infobyreq`; perf output `events`; Lua-side `print_event()` decodes `rwflag`, timestamps, sector, bytes, disk name, and comm.
- Dependencies: `bcc-lua`, Lua `ffi`, block-layer kprobes.
- Integration role: shows that the BCC ecosystem exposes similar tracing capabilities through Lua, not just Python.
- Risks: hardcodes `req->rq_disk`; compared with newer Python tools, compatibility handling is limited. The timestamp delta accumulation in Lua is somewhat ad hoc.
- Study notes: useful if researching non-Python frontends; the embedded C follows the classic BCC request-correlation pattern.
