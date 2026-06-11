# Research: sources/bpf-next/include/linux/dns_resolver.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dns_resolver.h`
Tiny interface for the kernel DNS resolver upcall path used by network filesystems. It imports the UAPI definitions and declares `dns_query()` with parameters for network namespace, RR type/name, options, result buffer, expiry, and invalidation. Integration role is a kernel-to-userspace resolution hook for CIFS DFS/AFS style consumers. Risk/study note: memory ownership and result format are not described here, so callers need the implementation/UAPI contract.
