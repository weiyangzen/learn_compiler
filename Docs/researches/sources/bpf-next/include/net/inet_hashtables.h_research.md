# Research: sources/bpf-next/include/net/inet_hashtables.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/inet_hashtables.h`
- Purpose: core IPv4 socket hash-table/bind-bucket infrastructure and fast-path lookup helpers.
- Important symbols: bind bucket types (`inet_bind_bucket`, `inet_bind2_bucket`), listen/established hash buckets, `inet_hashinfo`, bind hash functions, lookup helpers, reuseport helpers, and address/port cookie macros.
- Dependencies/integration: central to TCP/UDP demux, bind conflict checking, connect port allocation, and TIME_WAIT handling; interoperates with IPv6 through v4-mapped fields when enabled.
- Risks/study notes: “fastreuse”/“fastreuseport” flags are performance-critical cached predicates; the code relies on packed adjacent fields like `sk_portpair`/`sk_addrpair` for fast comparisons, making layout assumptions important.
