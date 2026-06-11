# Research: sources/bpf-next/net/x25/x25_route.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/x25_route.c`
- Purpose: route table management for X.25 address prefixes and ioctl control.
- Important symbols/config: global `x25_route_list`; `x25_add_route()`/`x25_del_route()` manage entries; `x25_get_route()` performs longest-significant-digits match; `x25_route_ioctl()` exposes add/delete via `SIOCADDRT`/`SIOCDELRT`.
- Dependencies/integration: used by connect and forwarding paths; tied to `ARPHRD_X25` devices in `init_net`.
- Risks/study notes: routes are stored as padded 15-digit strings plus `sigdigits`; matching is simple byte-prefix compare, so caller input normalization matters.
