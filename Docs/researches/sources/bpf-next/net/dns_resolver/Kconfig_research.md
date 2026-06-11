# Research: sources/bpf-next/net/dns_resolver/Kconfig

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dns_resolver/Kconfig`
- Purpose: build-time switch for the DNS resolver key type.
- Important symbols/config: `config DNS_RESOLVER`, `tristate`, `depends on KEYS`.
- Dependencies/integration: intended for CIFS/AFS-style kernel DNS lookups through the keyring/request-key path and a userspace helper.
- Risks/study notes: feature is unavailable without the key subsystem; help text ties behavior to `/sbin/dns.resolver` and `request-key.conf`, so runtime usefulness depends on userspace even when built.
