# Research: sources/bpf-next/net/dns_resolver/Makefile

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dns_resolver/Makefile`
- Purpose: object composition for the DNS resolver module.
- Important symbols/config: `obj-$(CONFIG_DNS_RESOLVER) += dns_resolver.o`, `dns_resolver-y := dns_key.o dns_query.o`.
- Dependencies/integration: builds a single `dns_resolver` module from the key-type implementation and the query entrypoint.
- Risks/study notes: no optional sub-objects here; all functionality is tied directly to `CONFIG_DNS_RESOLVER`.
