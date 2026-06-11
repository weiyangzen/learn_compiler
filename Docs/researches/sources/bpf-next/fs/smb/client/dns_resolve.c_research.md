# Research: sources/bpf-next/fs/smb/client/dns_resolve.c

Source group: `group-003660-88ce5f94dec8`
Grouped report: `Docs/researches/groups/group-003660-88ce5f94dec8_research.md`

## `sources/bpf-next/fs/smb/client/dns_resolve.c`
- Purpose: hostname/UNC-to-socket-address resolution for CIFS, including optional domain-qualified NetBIOS-name expansion.
- Important symbols: `dns_resolve_name()` first tries literal IP parsing via `cifs_convert_address()`, then optionally builds `name.dom` when the input looks like a NetBIOS name, then falls back to `dns_query()` through `resolve_name()`.
- Dependencies: kernel DNS resolver (`dns_query`), current net namespace, CIFS helpers `cifs_convert_address()` and `cifs_netbios_name()`, plus debug logging.
- Integration role: used by generic reconnect, DFS target parsing, and DFS root auto-resolution to translate hostnames into `sockaddr` for connection/session setup.
- Risks: domain-qualified resolution is only attempted for names classified as NetBIOS names; otherwise resolution goes directly to the raw name. Error reporting is intentionally coarse (`-EHOSTUNREACH` on parse failure after DNS success).
- Study notes: `resolve_name()` treats a positive return from `cifs_convert_address()` as success and `0` as “unable to determine ip address”; callers assume `sockaddr` output is fully populated when zero is returned.
