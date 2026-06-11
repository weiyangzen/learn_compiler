# Research: sources/bpf-next/net/l2tp/l2tp_ppp.c

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/l2tp/l2tp_ppp.c`
Implements the PPPoL2TP AF_PPPOX socket endpoint that bridges userspace/session sockets, PPP channels, and the core L2TP tunnel/session objects. Key pieces are `struct pppol2tp_session` (socket ownership/RCU linkage), socket ops (`pppol2tp_create/connect/release/sendmsg/recvmsg/getname`), PPP channel xmit (`pppol2tp_xmit`), control surfaces (`ioctl`, `setsockopt`, `getsockopt`), and per-net `/proc/net/pppol2tp`; it depends heavily on `l2tp_core.h`, PPP core (`ppp_register_net_channel`, `ppp_input`), PPPOX, UDP/IP sock state, and optional `CONFIG_L2TP_V3`/`CONFIG_PROC_FS`/`CONFIG_L2TP_DEBUGFS`. Integration role is “PPP pseudowire personality” for L2TP sessions, with session 0/0 treated specially as a tunnel-management socket; study refcount/RCU handoff around `sk_user_data`, session/tunnel creation paths, and state gating (`PPPOX_BOUND`/`CONNECTED`), because lifetime mistakes or inconsistent socket/session attachment would be the main risk surface.
