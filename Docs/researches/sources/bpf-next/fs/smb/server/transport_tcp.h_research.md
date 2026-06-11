# Research: sources/bpf-next/fs/smb/server/transport_tcp.h

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/transport_tcp.h`
- Purpose: external declarations for TCP transport lifecycle and interface management.
- Important symbols: `ksmbd_tcp_set_interfaces()`, `ksmbd_find_netdev_name_iface_list()`, `ksmbd_tcp_init()`, `ksmbd_tcp_destroy()`.
- Dependencies: forward declaration usage for `struct ksmbd_transport` and internal `struct interface`.
- Integration role: minimal surface consumed by startup/config and server init code.
- Risks: declares `ksmbd_free_transport()` but the implementation shown is `ksmbd_tcp_free_transport()`, so another declaration or macro may exist elsewhere; this is worth verifying in the broader tree.
- Study notes: use with `transport_tcp.c` to understand what parts are intentionally public.
