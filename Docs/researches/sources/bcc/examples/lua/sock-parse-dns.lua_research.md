# Research: sources/bcc/examples/lua/sock-parse-dns.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/sock-parse-dns.lua`
- Purpose: Lua socket-filter example parsing DNS/UDP packets and counting low-byte QTYPE frequency.
- Key symbols/config: array map of 256 counters; loopback socket filter accesses packet dissectors (`pkt.ip`, `ip.udp`), manually skips up to two QNAME labels, then increments `map[qtype]`.
- Integration/risk/study notes: parser is intentionally partial and assumes a very small QNAME shape; deeper labels or compressed names are not handled.
