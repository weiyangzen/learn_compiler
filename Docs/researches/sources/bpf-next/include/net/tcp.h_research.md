# Research: sources/bpf-next/include/net/tcp.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tcp.h`
Purpose: main TCP internal interface and constant catalog, spanning protocol limits, timers, option formats, socket helpers, congestion-control hooks, syncookies, fast open, retransmission queues, memory pressure, BPF hooks, auth integration, and ULP extensibility. Important symbols: `tcp_prot`, `tcp_congestion_ops`, `tcp_request_sock_ops`, `tcp_fastopen_context`, `tcp_skb_cb`, helpers like `before()/after()/between()`, `tcp_packets_in_flight()`, `tcp_under_memory_pressure()`, `tcp_fast_path_on()`, `tcp_reset_xmit_timer()`, `tcp_rtx_queue_*`, and large sets of transport entry points such as `tcp_v4_do_rcv()`, `tcp_sendmsg()`, `tcp_recvmsg()`, `tcp_close()`. Dependencies/integration: layers on `sock.h`, inet connection/timewait/request-sock infrastructure, syncookies, MPTCP, XFRM, memcg, BPF cgroup sockops, TCP-AO/MD5, and many per-config feature gates. Risks/study notes: this header is dense and cross-cutting; the biggest hazards are state-dependent helpers, queue/sequence-number wraparound logic, layout-sensitive `TCP_SKB_CB`, and config-driven behavior changes that silently replace real code with stubs.
