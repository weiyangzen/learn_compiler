# Research: sources/bpf-next/net/ipv4/raw.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/raw.c`
- Purpose: IPv4 raw socket implementation, including socket hashing, input fanout, ICMP error delivery, send paths with and without `IP_HDRINCL`, socket options, ioctls, procfs, and per-net sysctl setup.
- Important symbols: `raw_v4_hashinfo` and `raw_hash_sk()/raw_unhash_sk()` manage socket lookup buckets; `raw_v4_match()` is the core match predicate; `raw_v4_input()`/`raw_local_deliver()` clone-deliver inbound packets; `raw_err()` and `raw_icmp_error()` propagate ICMP control-plane errors; `raw_sendmsg()` plus `raw_send_hdrinc()` implement transmit; `raw_bind()`, `raw_recvmsg()`, `raw_setsockopt()/raw_getsockopt()` expose userspace behavior; `raw_prot` defines the protocol ops.
- Dependencies/configuration: integrates with routing, XFRM policy, netfilter CT reset on delivery, IP options/cmsgs, multicast routing ioctls, procfs, and optional compat/ioctl paths.
- Integration role: protocol backend for `SOCK_RAW` over IPv4 and a delivery endpoint for the IPv4 protocol dispatcher.
- Risks: `IP_HDRINCL` bypasses kernel header construction and imposes strict user header validity checks; broadcast sends require `SOCK_BROADCAST`; receive path clones packets per matching socket and may drop under memory pressure; ICMP filtering only applies for ICMP raw sockets via `ICMP_FILTER`.
- Study notes: separate the two send modes early: header-included versus kernel-built. The receive path is classic BSD-style demux by protocol/address/device with packet cloning.
