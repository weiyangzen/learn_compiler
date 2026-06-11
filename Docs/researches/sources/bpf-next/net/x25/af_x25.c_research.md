# Research: sources/bpf-next/net/x25/af_x25.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/af_x25.c`
- Purpose: main AF_X25 socket-family implementation, including socket lifecycle, address conversion, connect/listen/accept/send/recv, ioctl handling, notifier registration, and module init/exit.
- Important symbols/config: global tunables `sysctl_x25_*`; socket registry `x25_list` with `x25_find_listener()`/`x25_find_socket()`; protocol ops `x25_proto_ops`; `x25_rx_call_request()` handles inbound call setup; `x25_ioctl()` exposes X.25-specific control plane; `compat_x25_ioctl()` mirrors it for 32-bit.
- Dependencies/integration: relies on routing (`x25_get_route()`), neighbor/link management, frame encode/decode helpers, timers, proc/sysctl init, and `ETH_P_X25` packet dispatch.
- Risks/study notes: only supports `init_net`; many paths manually manage references and locks across socket/neighbor/route objects; connection setup requires pre-bind (`SOCK_ZAPPED` check), so autobind is intentionally unsupported.
