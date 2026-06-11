# Research: sources/bpf-next/include/linux/in6.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/in6.h`
Purpose: kernel-side IPv6 helpers and well-known constant declarations layered on top of UAPI `in6.h`.  
Important symbols: `struct sockaddr_inet` and extern/initializer pairs for wildcard, loopback, and multicast special addresses.  
Dependencies/integration: shared across networking subsystems that need compile-time initializers or common address symbols.  
Risks/study notes: comment explicitly warns that constants are in network byte order, unlike IPv4 equivalents.
