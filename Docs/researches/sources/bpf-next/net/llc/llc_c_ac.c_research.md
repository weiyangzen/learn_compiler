# Research: sources/bpf-next/net/llc/llc_c_ac.c

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/llc/llc_c_ac.c`
Defines a large library of LLC connection-state-machine actions: indication/confirmation tagging, PDU construction/transmission for SABME/DISC/DM/UA/FRMR/I/RR/RNR/REJ, timer start/stop, busy/ack/retry/window bookkeeping, reset/disconnect helpers, and timer callback entrypoints. Important symbols are the many `llc_conn_ac_*` functions plus `llc_process_tmr_ev`, `llc_conn_set_p_flag`, and the timer callbacks; dependencies are `llc_sock` state fields, LLC PDU builders/parsers, MAC header init, connection resend/send helpers, and socket backlog mechanics. Integration role is the action half of the LLC2 state machine; study notes are to track which actions consume or reuse the passed `skb`, how `ack_pf`/`ack_must_be_send`/`npta` adapt acknowledgement behavior, and how timer callbacks queue events when the socket is user-owned.
