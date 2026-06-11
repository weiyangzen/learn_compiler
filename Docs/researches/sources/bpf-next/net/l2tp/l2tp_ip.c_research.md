# Research: sources/bpf-next/net/l2tp/l2tp_ip.c

Source group: `group-004085-cf650e8e476a`
Grouped report: `Docs/researches/groups/group-004085-cf650e8e476a_research.md`

## `sources/bpf-next/net/l2tp/l2tp_ip.c`
- Purpose: IPv4 L2TPv3 plain-IP encapsulation transport and control socket family.
- Important symbols: `struct l2tp_ip_net` maintains per-net socket hash/bind tables; `struct l2tp_ip_sock` adds `conn_id` and `peer_conn_id`; `l2tp_ip_recv()` demuxes data vs control by the first 32-bit session ID; `l2tp_ip_bind()`/`connect()` bind sockets to tunnel IDs and addresses; `l2tp_ip_sendmsg()` prepends zero session ID for control traffic.
- Dependencies: depends on `l2tp_core.h`, `IPPROTO_L2TP` protocol registration, IPv4 routing, XFRM policy checks, and inet proto/protosw registration.
- Integration role: provides the `L2TPIP` userspace socket endpoint used by kernel-created IP-encap tunnels and by user daemons sending control frames, while delegating data packets into `l2tp_recv_common()`.
- Risks: bind uniqueness is enforced on `(local, remote, ifindex, conn_id)` and is custom to this module; receive path must distinguish session traffic from control traffic purely by on-wire layout; tunnel teardown is coupled to socket destroy via `l2tp_ip_destroy_sock()`.
- Study notes: data path is `l2tp_ip_recv()` -> `l2tp_v3_session_get()` -> `l2tp_recv_common()`. Control path is `l2tp_ip_recv()` with `session_id == 0`, then bind-table lookup and `sk_receive_skb()`.
