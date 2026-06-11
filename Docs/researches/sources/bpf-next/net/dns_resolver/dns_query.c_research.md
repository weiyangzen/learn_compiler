# Research: sources/bpf-next/net/dns_resolver/dns_query.c

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/dns_resolver/dns_query.c`
- Purpose: exported kernel API to resolve DNS data through the `dns_resolver` key type and userspace upcalls.
- Important symbols: `dns_query`.
- Dependencies/integration: depends on `dns_resolver_cache` from `dns_key.c`, `request_key_net`, `key_validate`, `user_key_payload_locked`, and optional invalidation via `key_invalidate`.
- Behavior: constructs a description of form `[type:]name`, runs `request_key_net()` under the special cache credentials, checks cached DNS error payloads, optionally copies the result into caller-owned memory, and returns result length or a negative error.
- Risks/study notes: rejects empty names, names shorter than 3 or longer than 255, and empty query types; `_result` memory ownership is on the caller; `invalidate=true` drops cache reuse after the read.
