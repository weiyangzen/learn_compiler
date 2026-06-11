# Research: sources/bpf-next/net/ipv4/gre_demux.c

Source group: `group-004064-650bb1264e15`
Grouped report: `Docs/researches/groups/group-004064-650bb1264e15_research.md`

## `sources/bpf-next/net/ipv4/gre_demux.c`
- Purpose: IPv4 GRE demultiplexer that registers `IPPROTO_GRE`, dispatches packets to GRE version handlers, and provides shared GRE header parsing helpers.
- Important symbols: `gre_proto[]` is the RCU-protected handler table; `gre_add_protocol()` / `gre_del_protocol()` install per-version handlers with `cmpxchg`; `gre_parse_header()` extracts GRE flags/key/seq/protocol and handles WCCP and ERSPAN quirks; `gre_rcv()` and `gre_err()` are the IP protocol callbacks.
- Dependencies/config: relies on `struct gre_protocol` consumers elsewhere, `inet_add_protocol()`/`inet_del_protocol()`, RCU, and helper routines from `net/gre.h` and `net/erspan.h`.
- Integration role: central GRE ingress dispatch point for IPv4, letting GRE tunnel variants plug in by version without each owning IP protocol registration.
- Risks/study notes: `gre_parse_header()` is ABI-relevant because it defines what flag combinations are accepted and how keys are synthesized for ERSPAN; deletion waits on `synchronize_rcu()`, so handler replacement/removal semantics matter for module unload paths.
