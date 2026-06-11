# Research: sources/bpf-next/net/ipv4/udp.c

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv4/udp.c`
- Purpose and role: core IPv4 UDP implementation, covering bind/port allocation, lookup/hash tables, send/receive paths, socket lifecycle, procfs iteration, per-netns table setup, and protocol registration via `struct proto udp_prot`.
- Important symbols and dependencies: `udp_lib_get_port()`, `__udp4_lib_lookup()`, `udp_sendmsg()`, `udp_recvmsg()`, `udp_rcv()`, `udp_lib_unhash()/rehash()`, GRO/GSO helpers, BPF hooks (`BPF_CGROUP_RUN_PROG_*`, `bpf_sk_lookup_enabled`), reuseport, XFRM, tunnel encapsulation, procfs/BPF iterators, and per-netns `udp_table`/`sysctl_udp_mem`.
- Risks and study notes: correctness depends on multi-hash locking/RCU ordering and careful memory accounting (`udp_rmem_release()`, producer queues); lookup fallback paths explicitly handle rehash races; tunnel/BPF/reuseport branches materially change receive and error behavior; good study anchors are port bind conflict rules, hash4 fast path, receive queue split (`sk_receive_queue` vs `reader_queue`), and how `udp_prot` wires this file into the socket layer.
