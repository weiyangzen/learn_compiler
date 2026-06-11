# Research: sources/bpf-next/net/llc/llc_c_ev.c

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/llc/llc_c_ev.c`
Defines the event recognizers and qualifiers for the LLC2 connection state machine, matching primitives, timers, and inbound PDU shapes/flags/sequence-number conditions. Important symbols are `llc_conn_ev_*` matchers, the helper window checks `llc_util_ns_inside_rx_window` and `llc_util_nr_inside_tx_window`, and qualifier helpers like `llc_conn_ev_qlfy_*` that inspect flags or set status codes on the event object. Integration role is the predicate half of the LLC2 state machine that gates which action/transition table entries fire; the main study point is understanding its inverted return convention (0 means match/success) and the distinction between “unexpected” and “invalid” sequence-number cases, which is essential for reading higher-level state tables.
