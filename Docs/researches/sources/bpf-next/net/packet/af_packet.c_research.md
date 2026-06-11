# Research: sources/bpf-next/net/packet/af_packet.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/packet/af_packet.c`
Purpose: core `AF_PACKET` implementation for raw/datagram packet sockets, including classic queued receive/send paths, mmap ring buffers (`TPACKET_V1/V2/V3`), fanout groups, multicast membership, bind/unbind, socket options, polling, and module/netns lifecycle.

Important symbols/configuration:
- `packet_create()`, `packet_release()`, `packet_bind()`, `packet_sendmsg()`, `packet_recvmsg()` implement the socket family entrypoints.
- `packet_rcv()` is the normal queued receive path; `tpacket_rcv()` is the mmap-ring receive path selected when `rx_ring.pg_vec` exists.
- Ring/mmap logic centers on `packet_set_ring()`, `packet_mmap()`, `packet_current_frame()`, and V3 block helpers such as `init_prb_bdqc()`, `prb_open_block()`, `prb_retire_current_block()`.
- Transmission splits between normal `packet_snd()` and ring-based `tpacket_snd()`, both feeding `packet_xmit()`, which optionally bypasses qdisc via `PACKET_SOCK_QDISC_BYPASS`.
- Fanout logic is global through `fanout_list`/`fanout_mutex`; `packet_rcv_fanout()` dispatches via hash/LB/CPU/random/QM/rollover/BPF modes.
- Socket options in `packet_setsockopt()`/`packet_getsockopt()` expose ring setup, versioning, auxdata, fanout, timestamping, vnet headers, loss mode, qdisc bypass, and TX offset semantics.

Dependencies:
- Heavy use of core net stack types: `sk_buff`, `net_device`, `packet_type`, socket queues, netdevice notifiers, rtnetlink, procfs, RCU, hrtimers, BPF filter programs, VLAN helpers, virtio-net helpers, and optional netfilter egress hooks.
- Includes local layout definitions from `internal.h`.

Integration role:
- This is the subsystem hub for `PF_PACKET`; `packet_proto`, `packet_family_ops`, per-net init, and `packet_netdev_notifier` register the family and keep sockets synchronized with device state.
- `diag.c` inspects the live `packet_sock` state defined and mutated here.

Risks:
- Concurrency is dense: `bind_lock`, `pg_vec_lock`, queue locks, RCU, and memory barriers (`smp_*`, `READ_ONCE/WRITE_ONCE`) are all correctness-critical.
- Ring-buffer ownership/status transitions are architecture-sensitive because of explicit dcache flushes and mmap’d userspace visibility.
- Several ABI constraints are baked in (`TPACKET` header sizes, status bits, vnet header sizes, fanout flags); regressions here break userspace packet capture/injection tools.
- `TPACKET_V3` timer/block retirement and freeze/thaw logic is subtle and easy to mis-handle under backpressure.

Study notes:
- Read in layers: socket lifecycle, normal RX/TX, mmap RX/TX, then fanout and ancillary features.
- Track the split between `SOCK_RAW` vs `SOCK_DGRAM`, and `TPACKET_V1/V2` vs `V3`; many branches exist only to preserve userspace ABI semantics.
- The comments at the top about link-layer header visibility are central to understanding header push/pull behavior.
