# Research: sources/bpf-next/security/tomoyo/network.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/security/tomoyo/network.c`
Implements TOMOYO network policy parsing, matching, auditing, and LSM-facing permission helpers for inet/unix sockets. Key pieces are `tomoyo_parse_ipaddr_union`, ACL dedupe/merge helpers, protocol/operation-to-MAC lookup tables (`tomoyo_inet2mac`, `tomoyo_unix2mac`), and the exported permission entry points for `bind`, `connect`, `listen`, and datagram `sendmsg`; it depends heavily on TOMOYO core types/functions from `common.h`, kernel socket structs, and `tomoyo_encode2()` for UNIX path logging. Integration-wise this is the network enforcement layer used by hooks in `tomoyo.c`; risks/study notes: raw sockets overload `port` with protocol, UNIX names may be abstract/non-NUL-terminated, and policy semantics depend on bitmaps plus address/number unions.
