# Research: sources/bpf-next/net/xdp/xsk.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/xdp/xsk.c`
- Purpose: main AF_XDP socket implementation: socket creation, bind, mmap/setup ABI, RX/TX wakeup rules, copy and zero-copy receive/transmit paths, shared UMEM handling, polling, cleanup, per-net tracking, and netdevice-notifier teardown.
- Important symbols/config: `xsk_bind()` wires socket queues, UMEM/pool ownership, shared-UMEM semantics, queue-id/device checks, and zero-copy/copy mode selection; `xsk_sendmsg()`/`xsk_recvmsg()` are wakeup triggers rather than payload I/O; `xsk_poll()` can drive TX in copy mode; `xsk_generic_rcv()`/`__xsk_map_redirect()` deliver packets into RX rings; `xsk_build_skb*()` constructs TX skbs from descriptors; `XDP_MAX_TX_SKB_BUDGET` and need-wakeup flags tune batching.
- Dependencies/integration: tied to XDP ring ABI, `xsk_queue.*`, `xsk_buff_pool.*`, UMEM, netdevice XSK ndo hooks, BPF redirect (`xskmap`), and per-net `net->xdp.list`.
- Risks/study notes: lifecycle and synchronization are intricate: mutexes, RCU, netdevice locks, workqueue teardown, shared-UMEM ownership, and destructor-based CQ completion all interact; user-visible “send/recv” mostly mean “kick the kernel/driver,” not copy application payload bytes.
