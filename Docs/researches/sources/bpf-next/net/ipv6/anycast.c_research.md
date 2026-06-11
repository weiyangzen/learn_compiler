# Research: sources/bpf-next/net/ipv6/anycast.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/anycast.c`
- Purpose: socket- and device-level IPv6 anycast membership management, including route/list bookkeeping and `/proc/net/anycast6` reporting.
- Important symbols: `ipv6_sock_ac_join()` / `ipv6_sock_ac_drop()` manage per-socket membership lists; `__ipv6_dev_ac_inc()` / `__ipv6_dev_ac_dec()` manage per-device `ifacaddr6` objects, routes, and solicited-node joins; global hash `inet6_acaddr_lst[]` accelerates address lookups.
- Dependencies: `inet6_dev`, per-net namespace state, FIB6 route allocation/deletion, address configuration helpers (`addrconf_*`), rtnetlink notifications, RCU plus `idev->lock` and `acaddr_hash_lock`.
- Integration role: supports user-visible anycast joins from sockets, maintains device anycast routes and neighbor-discovery side effects, and provides lookup helpers used elsewhere (`ipv6_chk_acast_addr*`).
- Risks: mixed refcount/RCU lifetime management around `ifacaddr6`; host/router behavior diverges based on forwarding flags; route/interface selection for `ifindex == 0` is policy-sensitive and can fail differently for hosts vs routers.
- Study notes: follow the lifetime of `aca` from `aca_alloc()` to `aca_put()`, and note that list insertion happens under `idev->lock` but global visibility also depends on hash insertion and route installation order.
