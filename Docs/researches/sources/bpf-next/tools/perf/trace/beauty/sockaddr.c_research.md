# Research: sources/bpf-next/tools/perf/trace/beauty/sockaddr.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/sockaddr.c`
Augmented-argument pretty-printer for socket addresses: it decodes family names through a generated table, then prints family-specific fields for `AF_LOCAL`, `AF_INET`, and `AF_INET6`, otherwise leaving only the family in the structure rendering. It depends on augmented syscall capture to see pointed memory; risks include partial family coverage and a plain `%s` print of `sun_path`, which won’t preserve abstract Unix socket semantics.
