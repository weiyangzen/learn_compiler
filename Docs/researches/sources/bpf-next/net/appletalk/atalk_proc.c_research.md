# Research: sources/bpf-next/net/appletalk/atalk_proc.c

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/appletalk/atalk_proc.c`
Purpose: `/proc/net/atalk/*` reporting for AppleTalk interfaces, routes, sockets, and AARP entries.

Important symbols/configuration:
- Seq iterators and show functions for:
  - `atalk/interface`
  - `atalk/route`
  - `atalk/socket`
  - `atalk/arp` via `aarp_seq_ops`
- Uses global AppleTalk lists/locks: `atalk_interfaces`, `atalk_routes`, `atalk_sockets`.

Dependencies/integration:
- Built only with `CONFIG_PROC_FS`.
- Initialized from `atalk_proc_init` called by `ddp.c` module init.
- Consumes `aarp_seq_ops` defined in `aarp.c`.

Risks:
- `atalk_seq_route_show` prints `atrtr_default` whenever set, regardless of iterator position, so output mixes default route with iterated route rows.
- Proc reporting relies on global init net only.

Study notes:
- Useful for mapping internal global lists to user-visible state while reading `ddp.c` and `aarp.c`.
