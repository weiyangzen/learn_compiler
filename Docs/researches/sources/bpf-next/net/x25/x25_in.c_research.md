# Research: sources/bpf-next/net/x25/x25_in.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/x25_in.c`
- Purpose: inbound X.25 packet-layer state machines and receive-side reassembly.
- Important symbols/config: `x25_queue_rx_frame()` reassembles M-bit fragments; `x25_state1_machine()` through `x25_state5_machine()` implement protocol states; `x25_process_rx_frame()` decodes and dispatches; `x25_backlog_rcv()` integrates with socket backlog.
- Dependencies/integration: depends on `x25_decode()`, timers, queue helpers, `x25_kick()`, and socket state from `af_x25.c`.
- Risks/study notes: reset-on-sequence-error behavior is aggressive; fragment reassembly bounds only up to `USHRT_MAX`; correctness depends on extended vs standard modulus handling.
