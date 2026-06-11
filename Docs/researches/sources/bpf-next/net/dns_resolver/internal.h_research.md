# Research: sources/bpf-next/net/dns_resolver/internal.h

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dns_resolver/internal.h`
- Purpose: private shared definitions for the DNS resolver sources.
- Important symbols: payload slots `dns_key_data` / `dns_key_error`, extern `dns_resolver_cache`, extern `dns_resolver_debug`, debug macros `kdebug`, `kenter`, `kleave`.
- Dependencies/integration: included by both `dns_key.c` and `dns_query.c`.
- Risks/study notes: debugging is runtime-gated by `dns_resolver_debug`; payload slot numbering is an internal ABI between preparse/read/query paths.
