# Research: sources/bpf-next/net/batman-adv/tp_meter.c

Source group: `group-004029-9464dcd0383e`
Grouped report: `Docs/researches/groups/group-004029-9464dcd0383e_research.md`

## `sources/bpf-next/net/batman-adv/tp_meter.c`
- Purpose: in-kernel throughput-meter implementation using batman-adv ICMP TP packets, with sender congestion control, ACK processing, receiver reordering, timers, and netlink result reporting.
- Important symbols: `batadv_tp_cwnd()/batadv_tp_update_cwnd()` and `batadv_tp_update_rto()` implement TCP-like RFC5681/RFC6298 behavior; `batadv_tp_send()` is the sender kthread; `batadv_tp_recv_ack()` handles duplicate ACK, fast retransmit, and fast recovery; `batadv_tp_recv_msg()` plus `batadv_tp_handle_out_of_order()` implement receiver-side accumulation and ACK generation.
- Dependencies/config: depends on routing/send for actual delivery, originator lookup, netlink notifications, delayed work, timers, kthreads, and UAPI packet formats `BATADV_TP_MSG` / `BATADV_TP_ACK`.
- Integration role: triggered from ICMP receive path in `routing.c`; reports results outward through netlink and shares the normal batman-adv routing path rather than a special transport.
- Risks/study notes: session lifetime is split across list membership, timer refs, delayed work, and thread refs, so refcount hygiene is critical; receiver startup requires the first packet at `BATADV_TP_FIRST_SEQ`, which the code explicitly notes makes initial loss fatal to session creation; comments acknowledge MSS/MTU assumptions may rely on fragmentation to stay correct.
