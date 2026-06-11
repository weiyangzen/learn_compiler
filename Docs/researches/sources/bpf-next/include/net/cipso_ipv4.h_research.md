# Research: sources/bpf-next/include/net/cipso_ipv4.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/cipso_ipv4.h`
Purpose: interface for CIPSO v4 labeled IPv4 options in the NetLabel subsystem. Important symbols: DOI/tag/mapping constants, `struct cipso_v4_doi`, `struct cipso_v4_std_map_tbl`, sysctl externs, DOI list/cache APIs, and socket/skbuff attribute helpers. Dependencies/integration: sits between IPv4 packets, NetLabel security attributes, request sockets, and per-DOI mapping/caching under `CONFIG_NETLABEL`. Risks/study notes: the non-`CONFIG_NETLABEL` stubs silently degrade most operations to `-ENOSYS`/no-op; fallback `cipso_v4_validate()` only checks structural syntax, not full semantic validity; DOI objects are refcounted and RCU-managed, so lifetime rules matter.
