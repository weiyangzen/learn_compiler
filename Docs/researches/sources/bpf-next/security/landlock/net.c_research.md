# Research: sources/bpf-next/security/landlock/net.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/net.c`
Purpose: Landlock TCP bind/connect rule insertion and socket enforcement. Important symbols: `landlock_append_net_rule()`, `current_check_access_socket()`, `hook_socket_bind()`, `hook_socket_connect()`, and the LSM hook table. Dependencies: socket/address-family kernel APIs, `audit.h`, `cred.h`, `ruleset.h`, `limits.h`. Integration role: implements port-based allow rules for handled TCP network actions, including audit payload population for IPv4/IPv6 and special `AF_UNSPEC` cases. Risks/study notes: only TCP is handled (`sk_is_tcp()`); address-family validation deliberately returns native protocol errors in some malformed cases to preserve userspace-visible semantics.
