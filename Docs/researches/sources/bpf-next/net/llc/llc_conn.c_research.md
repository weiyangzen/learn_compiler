# Research: sources/bpf-next/net/llc/llc_conn.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_conn.c`
- Purpose: runtime engine for LLC2 connections: dispatch events through the state machine, manage transmit/unacked queues, do socket lookup/creation, own timer defaults, and bridge LLC states to Linux `struct sock` states.
- Important symbols: `llc_conn_state_process()` is the top-level event executor; `llc_conn_service()` finds a transition and applies actions; `llc_exec_conn_trans_actions()` runs action arrays; `llc_build_offset_table()` precomputes event-bucket offsets; `llc_conn_send_pdus()` clones I-frames into `pdu_unack_q`; lookup helpers search SAP hash tables for established or listening sockets.
- Dependencies: consumes `llc_conn_state_table[]` from `llc_c_st.c`, event/action helpers from `llc_c_ev.h`/`llc_c_ac.h`, PDU mutators from `llc_pdu.h`, SAP hash tables from `llc_sap.h`, and Linux socket/backlog/RCU APIs.
- Integration role: central glue between packet ingress (`llc_input.c`/`llc_conn_handler()`), user-facing interfaces (`llc_if.c`), proc/sysctl observability, and action callbacks that emit PDUs or notifications.
- Risks/study notes: the event skb lifetime/ownership rules are strict; most entry points “consume” the skb. The offset-table scheme is compact but brittle because bucket ordering must stay aligned with `llc_c_st.c`. `llc_conn_send_pdus()` stores the original I-frame in `pdu_unack_q` and transmits a clone, so queue integrity matters for retransmission logic. `llc_sk_reset()` and `llc_sk_free()` intentionally purge queues and timers aggressively.
