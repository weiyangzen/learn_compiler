# Research: sources/bpf-next/net/dns_resolver/dns_key.c

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dns_resolver/dns_key.c`
- Purpose: defines the `dns_resolver` key type, parses payloads returned by userspace, and creates the dedicated cache keyring/credentials used for DNS lookups.
- Important symbols: `dns_resolver_preparse`, `dns_resolver_cmp`, `dns_resolver_read`, `key_type_dns_resolver`, `init_dns_resolver`, `exit_dns_resolver`, global `dns_resolver_cache`.
- Dependencies/integration: built on the kernel key subsystem, `user_key_payload`, `request_key` conventions, `keys/dns_resolver-type.h`, and local debug helpers from `internal.h`.
- Payload handling: supports normal NUL-terminated string answers with `#key=value` options and binary server-list payloads beginning with a zero marker; recognizes `dnserror=<errno>` and stores it in `prep->payload.data[dns_key_error]`.
- Risks/study notes: payload parsing is strict; server lists only accept content type `DNS_PAYLOAD_IS_SERVER_LIST` and version `1`; `dnserror` is constrained to `1..511`; negative lookup/server-list status can force a short expiry when the caller did not set one; description matching is case-insensitive and ignores a trailing dot, which matters for cache hit behavior.
