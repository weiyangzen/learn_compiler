# Research: sources/bpf-next/include/net/llc_c_ev.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/llc_c_ev.h`
- Purpose: defines LLC connection FSM event types, event IDs, event-qualifier IDs, per-skb event payload layout, and event/qualifier function prototypes.
- Important symbols: `struct llc_conn_state_ev` stored in `skb->cb`, `llc_conn_ev()` accessor, event IDs such as `LLC_CONN_EV_RX_*`, timer-expiry events, and qualifier functions like `llc_conn_ev_qlfy_retry_cnt_lt_n2`.
- Dependencies: `net/sock.h` for `struct sock`; uses skb control buffer as the transport for state-machine metadata.
- Integration role: transition tables in `llc_c_st.h` match incoming events to qualifiers/actions. `llc_conn_space()` is a small inline receive-buffer admission test likely used by event qualification or data delivery logic.
- Risks: `skb->cb` is overloaded storage with no compile-time ownership enforcement; any competing user of control-buffer bytes would corrupt event interpretation. The event space is extensive and partly marked “NOT_USED”, which raises maintenance risk.
- Study notes: understand this header together with `llc_c_st.h`: events identify what happened, qualifiers gate whether it matters in the current state, and action tables do the work.
