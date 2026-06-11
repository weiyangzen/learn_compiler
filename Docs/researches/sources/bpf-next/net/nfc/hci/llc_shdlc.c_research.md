# Research: sources/bpf-next/net/nfc/hci/llc_shdlc.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/hci/llc_shdlc.c`
- Purpose: full SHDLC link-layer engine implementing connection setup, sequencing, acknowledgments, retransmission, and receive readiness.
- Important symbols: `enum shdlc_state`; `struct llc_shdlc`; timers `connect_timer`, `t1_timer`, `t2_timer`; receive/send handlers `llc_shdlc_handle_rcv_queue` and `llc_shdlc_handle_send_queue`; state machine worker `llc_shdlc_sm_work`; connection entry points `llc_shdlc_connect/disconnect`.
- Dependencies: uses workqueues, timers, SKB queues, driver TX callback, and HCI RX callback. Constants embed protocol behavior such as `SHDLC_MAX_WINDOW`, T1/T2 timings, frame header bit layouts, and supported U/S frame variants.
- Integration role: provides reliable framed transport under HCI when the controller link requires SHDLC rather than raw passthrough.
- Risks: concurrency is subtle because timers schedule the same worker that also handles RX and retransmit; `hard_fault` is sticky and drives link failure reporting; sequence arithmetic is modulo 8 and heavily dependent on helper predicates; comments note unsupported/reset edge cases and one typo suggests limited polish in exceptional branches.
- Study notes: read the state machine in `llc_shdlc_sm_work()` together with `llc_shdlc_rcv_*` helpers; that is the real protocol implementation, not the wrapper ops at the bottom.
