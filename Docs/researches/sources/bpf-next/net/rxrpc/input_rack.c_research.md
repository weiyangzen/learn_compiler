# Research: sources/bpf-next/net/rxrpc/input_rack.c

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/input_rack.c`
Implements the 2024 RACK-TLP loss-detection logic for RxRPC. Core routines are `rxrpc_input_rack_one()`, `rxrpc_rack_detect_loss_and_arm_timer()`, `rxrpc_tlp_calc_pto()`, `rxrpc_tlp_send_probe()`, `rxrpc_tlp_process_ack()`, and `rxrpc_rack_timer_expired()`, with per-segment transmit metadata stored in `rxrpc_txqueue`. Integration role is downstream of ACK processing in `input.c` and upstream of retransmission in `call_event.c`; study notes: this code depends heavily on timestamp monotonicity, `UINT_MAX` as a lost-sentinel for `segment_xmit_ts`, and correct interaction with congestion recovery state.
