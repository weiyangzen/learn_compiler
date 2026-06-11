# Research: sources/bpf-next/include/net/ioam6.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/ioam6.h`
- Purpose: IPv6 IOAM namespace/schema runtime objects and service API.
- Important symbols: `struct ioam6_namespace`, `ioam6_schema`, `ioam6_pernet_data`, lookup/fill helpers, trace-node-length computation, init/exit, tunnel init/exit, and event emission.
- Dependencies/integration: per-net storage hangs off `net->ipv6.ioam6_data`; uses rhashtable, RCU, and IOAM UAPI/genl headers.
- Risks/study notes: namespaces and schemas reference each other via RCU pointers; visible API suggests dynamic schema registration plus packet trace insertion.
