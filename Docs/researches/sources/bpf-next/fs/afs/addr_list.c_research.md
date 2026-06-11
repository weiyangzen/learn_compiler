# Research: sources/bpf-next/fs/afs/addr_list.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/afs/addr_list.c`
Purpose: lifecycle and construction of server address lists and parsed VL server lists. Key symbols: `afs_alloc_addrlist()`, `afs_put/get_addrlist()`, `afs_parse_text_addrs()`, `afs_dns_query()`, `afs_merge_fs_addr4/6()`, `afs_set_peer_appdata()`.
Dependencies: DNS resolver, RxRPC peer objects, VL server list/server allocators, and `internal.h` tracing/types. Integration role: converts config/DNS address strings into ordered deduplicated peer lists for server/VL communication.
Risks: address parsing is strict and returns `-EINVAL` for malformed bracket/port forms; peer ordering is by peer pointer, which is an implementation detail but intentionally used to diff old/new lists. Study notes: IPv4 entries are kept before IPv6 via `nr_ipv4` partitioning.
