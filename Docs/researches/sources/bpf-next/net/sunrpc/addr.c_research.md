# Research: sources/bpf-next/net/sunrpc/addr.c

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/sunrpc/addr.c`
- Purpose: converts between socket addresses, presentation addresses, and RPC universal addresses for IPv4/IPv6.
- Important symbols/dependencies: `rpc_ntop()`, `rpc_pton()`, `rpc_sockaddr2uaddr()`, and `rpc_uaddr2sockaddr()`. IPv6 support is conditional; scope-ID parsing resolves link-local `%scope` values via device lookup or numeric interface index in the target net namespace.
- Integration/risk/study notes: universal addresses encode port as `.hibyte.lobyte`, matching rpcbind/NFS expectations. Most helpers return `0` on parse/truncation failure rather than errno, so callers must treat zero-length results as errors. Scope IDs are only accepted for link-local IPv6 addresses, which is an intentional validation boundary.
