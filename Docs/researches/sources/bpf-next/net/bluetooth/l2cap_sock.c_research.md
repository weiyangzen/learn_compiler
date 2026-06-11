# Research: sources/bpf-next/net/bluetooth/l2cap_sock.c

Source group: `group-004035-dad1ff0bc148`
Grouped report: `Docs/researches/groups/group-004035-dad1ff0bc148_research.md`

## `sources/bpf-next/net/bluetooth/l2cap_sock.c`
Purpose: kernel socket-layer implementation for Bluetooth L2CAP, translating generic `socket` / `sock` operations into `l2cap_chan` lifecycle, state, flow-control, and option handling. It is the main bridge between userspace socket syscalls and the internal BlueZ/L2CAP channel engine.

Important symbols/configuration: `l2cap_sock_ops` exposes the protocol ops (`bind`, `connect`, `listen`, `accept`, `sendmsg`, `recvmsg`, `setsockopt`, `getsockopt`, `shutdown`, `release`); `l2cap_chan_ops` is the callback vtable used by the L2CAP core (`new_connection`, `recv`, `ready`, `teardown`, `alloc_skb`, etc.); `l2cap_sock_init()` seeds per-socket channel defaults; `l2cap_sock_alloc()` allocates `sock` plus `l2cap_chan`; `l2cap_init_sockets()`/`l2cap_cleanup_sockets()` register the protocol family and procfs entry. Runtime feature gates visible here include `enable_ecred`, `disable_ertm`, capability checks such as `CAP_NET_BIND_SERVICE` and `CAP_NET_RAW`, and LE-vs-BR/EDR address/type validation.

Dependencies: Linux socket core (`struct socket`, `struct sock`, wait queues, skb queues, `sockptr_t` helpers), Bluetooth core helpers (`bt_sock_*`, `hci_sockcm_init`, `bt_accept_*`, `bdaddr_type_*`), HCI/L2CAP internals (`l2cap_chan_*`, `l2cap_add_psm`, `l2cap_chan_connect`, `l2cap_chan_reconfigure`, `hci_conn_get_phy`, `smp_conn_security`), and security/filter paths (`sk_filter`, `security_sk_clone`).

Integration role: inbound connections arrive through `l2cap_sock_new_connection_cb()` and are wrapped as child sockets; data path uses `l2cap_sock_sendmsg()` and `l2cap_sock_recv_cb()`/`l2cap_sock_recvmsg()`; shutdown/release coordinates socket flags, channel refs, and connection locks to close cleanly; getsockopt/setsockopt expose both legacy `SOL_L2CAP` options and newer `SOL_BLUETOOTH` controls such as `BT_SECURITY`, `BT_MODE`, `BT_PHY`, and LE MTUs.

Risks: this file is highly concurrency-sensitive, with mixed socket locks, channel locks, connection mutexes, wait queues, and explicit refcount holds (`sock_hold`, `l2cap_chan_hold_unless_zero`, `l2cap_conn_hold_unless_zero`); deferred setup and teardown paths mutate both `sk->sk_state` and `chan->state`, so ordering bugs could surface as races or wakeup mismatches; receive-buffer backpressure is subtle, especially the `rx_busy` list for ERTM/LE/ECRED where frames are already acked and cannot simply be dropped; option validity depends heavily on channel type, mode, and address family, so ABI regressions are easy if new modes/options are added.

Study notes: trace the object ownership model first (`sock` owns `l2cap_pinfo`, which points at `l2cap_chan`, while `chan->data` points back to `sock`); compare the legacy `L2CAP_OPTIONS` path against newer `BT_*` sockopts because they intentionally diverge for LE and ECRED; the mode-selection logic is worth careful review, especially `l2cap_set_mode()` and the `disable_ertm` checks, because the condition style is easy to misread and differs from other mode gates in this file.
