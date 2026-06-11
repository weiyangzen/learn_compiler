# Research: sources/bpf-next/include/linux/inet.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/inet.h`
Purpose: generic kernel inet parsing/formatting support declarations.  
Important symbols: `INET_ADDRSTRLEN`, `INET6_ADDRSTRLEN`, IPv4/IPv6 text parsers, scoped `inet_pton_with_scope()`, and `inet_addr_is_any()`.  
Dependencies/integration: bridges socket address parsing with network namespaces.  
Risks/study notes: this is API-only; scoped parsing semantics likely depend on namespace/device resolution not visible here.
