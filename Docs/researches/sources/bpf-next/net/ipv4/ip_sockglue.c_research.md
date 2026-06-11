# Research: sources/bpf-next/net/ipv4/ip_sockglue.c

Source group: `group-004066-f532e8c28a43`
Grouped report: `Docs/researches/groups/group-004066-f532e8c28a43_research.md`

## `sources/bpf-next/net/ipv4/ip_sockglue.c`
- Purpose: IPv4 socket API glue. It translates `SOL_IP` control messages and socket options to/from `inet_sock` state, multicast membership operations, error queue delivery, and ancillary data generation.
- Important symbols: `ip_cmsg_recv_offset()` emits receive-side cmsgs like `IP_PKTINFO`, `IP_TTL`, `IP_TOS`, `IP_RETOPTS`, checksum, orig dst, frag size, and security context; `ip_cmsg_send()` parses outbound cmsgs into `ipcm_cookie`; `do_ip_setsockopt()` / `do_ip_getsockopt()` are the main option dispatchers; `ip_recv_error()` drains `MSG_ERRQUEUE`; `ipv4_pktinfo_prepare()` snapshots routing-derived pktinfo into `skb->cb`.
- Dependencies/configuration: depends on `inet_sk` bitflags and per-socket state, routing helpers, multicast control helpers (`ip_mc_*`), XFRM policy socket options, LSM security (`security_socket_getpeersec_dgram`, secctx conversion), netfilter sockopt fallbacks, and compat syscall translation paths. IPv6-mapped cmsg support is compiled under `CONFIG_IPV6`.
- Integration role: this file is the user/kernel control plane for IPv4 sockets. Send paths use its `ipcm_cookie` population; receive/error paths use its ancillary-data formatting; routing and multicast subsystems rely on it to expose configuration safely to userspace.
- Risks: many socket options have type/length ambiguities (`int` vs `u8`) and privilege checks; multicast filter copying has overflow/size checks that are security-sensitive; `ipv4_pktinfo_prepare()` intentionally overlays `skb->cb`, so ordering relative to other users of `IPCB/IP6CB` matters; error queue cmsg generation depends on partially synthesized skb metadata.
- Study notes: map each sockopt branch to the specific `inet_sock` field/bit it mutates; examine which options are lockless vs `sockopt_lock_sock()` protected; follow how error provenance is encoded in `sock_exterr_skb` and later rehydrated by `ip_recv_error()`.
