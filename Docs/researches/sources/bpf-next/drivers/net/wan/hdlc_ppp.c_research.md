# Research: sources/bpf-next/drivers/net/wan/hdlc_ppp.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/hdlc_ppp.c`
- Purpose: PPP over HDLC with in-kernel handling of LCP/IPCP/IPV6CP state machines, basic config negotiation, and LCP echo keepalives.
- Important symbols/config: `struct ppp` owns three `struct proto` control protocols; `cp_table` encodes the FSM; `ppp_cp_event()` drives transitions and side effects; `ppp_rx()` parses control packets and dispatches events; defaults in `ppp_ioctl()` are `req_timeout=2`, `cr_retries=10`, `keepalive_interval=10`, `keepalive_timeout=60`.
- Dependencies: generic HDLC core, timers, SKB queueing, and PPP framing constants defined locally.
- Integration role: installs `header_ops`, sets `ARPHRD_PPP`, drives dormant state from LCP up/down, and starts IPCP/IPV6CP automatically when LCP opens.
- Risks/study notes: only a narrow subset of PPP negotiation options is accepted; unsupported options are rejected/nak’d. `tx_queue` is a global static queue, not per-device, so multi-device behavior deserves scrutiny. RX path always frees the skb and returns `NET_RX_DROP` after internal handling because packets are consumed as control traffic.
