# Research: sources/bpf-next/net/netlink/genetlink.h

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/netlink/genetlink.h`
Tiny synchronization bridge between generic netlink and core netlink. It only exposes the destruction counter and waitqueue needed so `af_netlink.c` can safely coordinate `NETLINK_GENERIC` socket release with family teardown.

Important symbols: `genl_sk_destructing_cnt` and `genl_sk_destructing_waitq`. These are incremented/decremented around generic-netlink socket removal paths in the visible sources.

Dependencies/integration: included by `af_netlink.c` and defined in `genetlink.c`. It exists purely to avoid circular implementation knowledge leaking through larger headers.

Risks/study notes: small header, but its globals are central to avoiding use-after-free during family unregister. Follow both decrement/wakeup sites before changing lifecycle code.
