# Research: sources/bcc/examples/lua/sock-protolen.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/sock-protolen.lua`
- Purpose: sums packet bytes per IP protocol instead of packet counts.
- Key symbols/config: typed array map (`uint32_t` -> `uint64_t`), socket program does `xadd(map[proto], skb.len)`.
- Integration/risk/study notes: array avoids key allocation overhead; still loopback-only.
