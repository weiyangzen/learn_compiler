# Research: sources/bpf-next/net/sctp/transport.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/sctp/transport.c`
Purpose: SCTP remote-path object management: allocation, timers, PMTU/PLPMTUD, congestion control, route caching, reference counting, and retransmission triggering.

Important symbols/configuration: lifecycle helpers `sctp_transport_new/free/put/hold`, timer reset helpers (`reset_t3_rtx`, `reset_hb_timer`, `reset_reconf_timer`, `reset_probe_timer`), PMTU functions (`sctp_transport_pmtu`, `sctp_transport_update_pmtu`, PLPMTUD state machine helpers), congestion control (`update_rto`, `raise_cwnd`, `lower_cwnd`, `burst_limited/reset`), and routing helpers (`route`, `dst_release`, `dst_confirm`).

Dependencies: per-net SCTP tunables, association state (`pathmtu`, `rto_*`, fast recovery flags), dst cache and AF-specific callbacks, timer event generators, outqueue retransmit logic, and PLPMTUD constants/helpers.

Integration role: represents one peer transport address inside an SCTP association and is the main unit for per-path health, RTT/RTO, cwnd, PMTU, and retransmission behavior.

Risks: heavy timer/refcount coupling; every successful `mod_timer()` on an inactive timer must pair with a later `sctp_transport_put()`. PLPMTUD has multiple states (`BASE/SEARCH/COMPLETE/ERROR`) with distinct transitions on probe success/failure/PTB reports, and wrong transitions would desync association PMTU. `sctp_transport_update_pmtu()` has separate paths for PLPMTUD-enabled and dst-driven PMTU changes.

Study notes: start with `sctp_transport_init()` for baseline fields, then read `update_rto()` and `raise/lower_cwnd()` for transport behavior. The PLPMTUD code is mostly self-contained and updates `pathmtu` via `sctp_assoc_sync_pmtu()`.
