# Research: sources/bpf-next/net/netfilter/nf_conntrack_amanda.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_amanda.c`
- Purpose: conntrack helper for Amanda backup control traffic over UDP, parsing server replies and installing TCP expectations for follow-on channels.
- Important symbols/configuration: helper name `amanda`; tunables are `master_timeout` and textsearch algorithm `ts_algo`; `search[]` defines tokenized protocol strings; `amanda_help()` scans reply payload, refreshes master timeout, parses advertised ports, and allocates expectations; optional NAT mangling is delegated through `nf_nat_amanda_hook`.
- Dependencies/integration/risk/study notes: depends on textsearch, conntrack helper/expect APIs, and optional NAT helper module. Risks are parser fragility on malformed payloads, bounded but repeated expectation creation over multiple keywords, and helper behavior only on reply direction. Best study path is helper init/textsearch setup, then `amanda_help()` expectation creation flow.
