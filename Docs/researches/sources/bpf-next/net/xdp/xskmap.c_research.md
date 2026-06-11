# Research: sources/bpf-next/net/xdp/xskmap.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/xdp/xskmap.c`
- Purpose: BPF `XSKMAP` implementation for redirecting XDP frames to AF_XDP sockets.
- Important symbols/config: `xsk_map_alloc()` validates key/value sizes and flags; `xsk_map_update_elem()` installs an XDP socket from an fd and tracks reverse membership via `xsk_map_node`; `xsk_map_redirect()` delegates to `__bpf_xdp_redirect_map()`; `xsk_map_try_sock_delete()` removes dead sockets safely.
- Dependencies/integration: links BPF map operations with AF_XDP socket lifetime from `xsk.c`; uses RCU for fast lookup during redirect.
- Risks/study notes: update/delete paths must maintain both map entry state and per-socket backreferences; only sockets with an RX ring are accepted into the map.
