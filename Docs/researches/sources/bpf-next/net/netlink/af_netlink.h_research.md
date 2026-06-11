# Research: sources/bpf-next/net/netlink/af_netlink.h

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/netlink/af_netlink.h`
Defines the private netlink socket and per-protocol table state used by `af_netlink.c` and other netlink subsystems. It is the internal contract for netlink core, not a userspace UAPI header.

Important symbols: `enum` netlink flags (`NETLINK_F_*`), `NLGRPSZ()` / `NLGRPLONGS()` sizing macros, `struct netlink_sock`, `nlk_sk()` container helper, `nlk_test_bit()`, and `struct netlink_table`. `struct netlink_sock` carries ABI-relevant state such as `portid`, destination fields, multicast membership, dump callback state, protocol callbacks, and rhashtable/RCU linkage.

Dependencies/integration: relies on `struct sock`, `rhashtable`, and atomics; exported globals `nl_table` and `nl_table_lock` are shared across core, diag, and generic netlink. Multicast group sizing macros are reused in diag and policy dumping paths.

Risks/study notes: `struct sock` must stay first for container casting, and `groups` sizing depends on `NLGRPSZ()` semantics. When reading call sites, distinguish flag bits in `flags` from congestion bit(s) in `state`.
