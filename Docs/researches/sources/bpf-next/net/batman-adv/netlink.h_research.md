# Research: sources/bpf-next/net/batman-adv/netlink.h

Source group: `group-004028-e0d4d96debae`
Grouped report: `Docs/researches/groups/group-004028-e0d4d96debae_research.md`

## `sources/bpf-next/net/batman-adv/netlink.h`
- Purpose: public declarations for the batman-adv generic-netlink subsystem.
- Important symbols: register/unregister hooks, lookup helpers `batadv_netlink_get_meshif()` and `batadv_netlink_get_hardif()`, TP meter notification API, and exported `batadv_netlink_family`.
- Dependencies: uses `main.h` types, `netlink_callback`, and fixed-width integer types.
- Integration role: thin header consumed by dump/notify code in other subsystems such as multicast and originator handling.
- Risks/study notes: semantics of returned references are not documented here; callers must follow the `.c` implementation for refcount ownership.
