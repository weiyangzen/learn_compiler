# Research: sources/bpf-next/security/apparmor/include/net.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/net.h`
Purpose: network mediation API, network permission constants, socket security context, and audit helpers.

Important symbols/configuration: `AA_MAY_SEND/RECEIVE/...`, `struct aa_sk_ctx` carrying subject/peer labels, `DEFINE_AUDIT_NET`/`DEFINE_AUDIT_SK`, and entry points for AF-level, socket-level, file-backed socket, and secmark checks.

Dependencies/integration: used by generic net mediation and AF_UNIX-specific logic; file revalidation in `file.c` reaches `aa_sock_file_perm()` via this interface.

Risks: peer caching uses RCU pointers plus `peer_lastupdate` pointer comparison, so stale-peer handling is subtle.

Study notes: distinguish FS-like socket perms (`NET_FS_PERMS`) from peer mediation (`NET_PEER_MASK`).
