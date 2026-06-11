# Research: sources/bcc/examples/lua/sock-parse-http.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/sock-parse-http.lua`
- Purpose: socket-filter example counting common HTTP methods/responses on loopback TCP traffic.
- Key symbols/config: hash map keyed by 4-byte method prefix; filter requires ingress loopback traffic, checks first 4 bytes for `HTTP/GET /POST/PUT /HEAD/DELE`, then increments hash entries.
- Integration/risk/study notes: only matches fixed prefixes and short payload availability; method decoding uses raw 32-bit network-order keys converted with `bpf.ntoh`.
