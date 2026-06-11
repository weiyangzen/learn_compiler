# Research: sources/bcc/examples/lua/kprobe-latency.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/kprobe-latency.lua`
- Purpose: pure-Lua BPF example measuring block I/O latency and rendering a text histogram.
- Key symbols/config: shared hash `map` stores start times keyed by request pointer; `lat_map` array holds histogram bins; probes `blk_start_request` and `blk_account_io_done`.
- Integration/risk/study notes: uses the Lua BPF DSL rather than embedded C; histogram scale is approximate (`3 * log2(delta)`), and request-pointer reuse or missing start events can skew counts.
